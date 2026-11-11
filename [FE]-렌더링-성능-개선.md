# 하루들 렌더링 성능 개선

## 성능 개선 대상

하루들의 피드는 다른 사람이 만든 네 컷 만화를 보고, 좋아요를 누르고, 다음 일기를 불러오는 화면이다. 그중 **사용자가 자주 접하고, 한 번의 조작으로 불필요한 리렌더링이 많이 발생한 피드 더 보기와 토스트**를 우선 개선했다.

1. **피드 더 보기**를 누르면 새 카드를 불러오는 동안과 목록에 붙인 직후에 기존 카드가 모두 다시 렌더링됐다. 피드를 더 불러올수록 같은 조작에 영향을 받는 카드도 늘어나는 구조라 첫 번째 대상으로 잡았다.
2. **토스트**가 뜨거나 사라질 때는 토스트와 별개인 좋아요 버튼과 피드 목록까지 다시 렌더링됐다. 카드 개선 후에도 공용 `ToastContext`를 구독하는 컴포넌트에서 이 문제가 남아 있어 두 번째로 잡았다.

휴대폰에서 피드를 스크롤하다가 더 보기를 누르는 행동을 측정 기준으로 삼았다. 그리고 더 보기로 새 카드를 불러올 때, 기존 카드가 다시 렌더링되는지 확인했다. 기존 카드의 리렌더링 횟수를 개선 전후로 비교했다.



응. **내용이 바뀌지 않은 컴포넌트의 리렌더링을 0회로 줄이는 것**을 개선 목표로 쓰면 돼.

## 측정 방법과 개선 목표

macOS의 Chrome에서 React 19.2.8 개발 서버와 MSW를 사용했다. 화면 크기는 `390 × 844`로 맞췄고, CPU와 네트워크 스로틀링은 적용하지 않았다. 피드 카드 20개가 표시된 상태에서 더 보기를 한 번 눌렀다. React DevTools Profiler로 리렌더링 횟수와 원인, 렌더링 시간을 확인했다.

- **피드 더 보기**는 새 카드를 불러오는 동안 기존 카드가 다시 렌더링되는 횟수를 0회로 줄이는 것이 목표였다.
- **토스트**는 뜨거나 자동으로 사라질 때 좋아요 버튼, 피드 목록, 알림 컴포넌트가 다시 렌더링되는 횟수를 각각 0회로 줄이는 것이 목표였다.

## 1. 피드 더 보기에서 기존 카드 리렌더링 줄이기

더 보기를 한 번 누르면 기존 카드 20개가 각각 두 번씩 다시 렌더링됐다. 기존 카드 데이터는 같은 객체를 유지했는데, Profiler에서 `FeedItem`의 `onCategoryClick` prop이 바뀐 것을 확인했다. `FeedPage`가 렌더링될 때마다 `handleCategoryChange`를 새로 만들고 있었다.

`FeedItem`에 `React.memo`를 적용하고 `handleCategoryChange`를 `useCallback`으로 감쌌다. `categoryId`, `setSearchParams`, `track`을 의존성에 포함해 카테고리가 바뀌면 핸들러에도 반영되도록 했다. 더 보기에서는 기존 카드 데이터와 콜백의 참조가 유지돼 기존 카드의 렌더링을 건너뛸 수 있었다.


| 더 보기 1회 | 개선 전 | 개선 후 |
| --- | ---: | ---: |
| **기존 카드 리렌더링 합계** | **40회** | **0회** |

| 개선 전 | 개선 후 |
| :---: | :---: |
| ![더 보기 개선 전 Profiler](https://raw.githubusercontent.com/wiki/woowacourse-teams/2026-Harudle/images/rendering-performance/feed-profiler-before.png) | ![더 보기 개선 후 Profiler](https://raw.githubusercontent.com/wiki/woowacourse-teams/2026-Harudle/images/rendering-performance/feed-profiler-after.png) |

| 개선 전 | 개선 후 |
| :---: | :---: |
| [더 보기 개선 전 영상](https://github.com/user-attachments/assets/7a50f626-4f2d-4c46-b7b5-c7b57d5e9fd2) | [더 보기 개선 후 영상](https://github.com/user-attachments/assets/cd04b759-a2aa-4692-a079-61479b729d83) |

> 지금은 첫 피드 화면이 20개밖에 없는데, 더보기 횟수를 증가시키면 증가시킬수록 효과가 더 좋아질 것이다.

## 2. 토스트가 뜨고 사라질 때 피드 리렌더링 줄이기

카드에 `React.memo`를 적용한 뒤에도 토스트가 뜨거나 사라질 때 `FeedLikeButton` 20개가 다시 렌더링됐다. Profiler에 표시된 원인은 `Context changed`였다. `ToastProvider`의 토스트 목록이 바뀔 때마다 `deleteToast`, `updateToast`와 Context `value` 객체가 새로 만들어져 피드의 구독 컴포넌트까지 업데이트되고 있었다.

`deleteToast`와 `updateToast`에 `useCallback`을 적용하고, 이미 메모이제이션된 `addToast`와 함께 `useMemo`로 `value`를 감쌌다. Context에는 토스트 목록을 조작하는 함수만 들어 있어, Provider 내부의 목록이 바뀌어도 `value`의 참조를 유지할 수 있었다.

개선 전후 모두 카드의 `memo`를 유지하고 피드 화면에서 토스트 알림을 보기 위해 MSW에서 더 보기 요청을 실패시켰다.

| 측정 대상 | 토스트 나타날 때 개선 전 → 후 | 토스트 사라질 때 개선 전 → 후 |
| --- | ---: | ---: |
| `FeedLikeButton` 리렌더링 | 20회 → 0회 | 20회 → 0회 |
| `FeedItemList` 리렌더링 | 1회 → 0회 | 1회 → 0회 |
| `FeedNotifications` 리렌더링 | 1회 → 0회 | 1회 → 0회 |
| 이 커밋의 React 렌더링 시간 | 101.4ms → 1.3ms | 92.0ms → 0.7ms |

토스트는 정상적으로 표시되고 사라졌다. 두 커밋을 합쳐 좋아요 버튼의 리렌더링은 **40회에서 0회**로 줄었다. 

| 개선 전 | 개선 후 |
| :---: | :---: |
| **토스트 표시**<br>![표시 개선 전](https://raw.githubusercontent.com/wiki/woowacourse-teams/2026-Harudle/images/rendering-performance/toast-profiler-before-show.png) | **토스트 표시**<br>![표시 개선 후](https://raw.githubusercontent.com/wiki/woowacourse-teams/2026-Harudle/images/rendering-performance/toast-profiler-after-show.png) |
| **토스트 제거**<br>![제거 개선 전](https://raw.githubusercontent.com/wiki/woowacourse-teams/2026-Harudle/images/rendering-performance/toast-profiler-before-dismiss.png) | **토스트 제거**<br>![제거 개선 후](https://raw.githubusercontent.com/wiki/woowacourse-teams/2026-Harudle/images/rendering-performance/toast-profiler-after-dismiss.png) |

| 개선 전 | 개선 후 |
| :---: | :---: |
| [토스트 개선 전 영상](https://github.com/user-attachments/assets/6974748b-2570-492c-ab50-f6e1d9dd12a2) | [토스트 개선 후 영상](https://github.com/user-attachments/assets/b8683537-b96d-4f90-84b1-a8e2fb42cf9c) |





