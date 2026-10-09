# AI Collaboration Report — Iteration 1 — Prompt Log

Prompts for [AI Collaboration Report — Iteration 1](https://github.com/snuhcs-course/swpp-2026-project-team-18/wiki/AI-Collaboration-Report-%E2%80%94-Iteration-1),
quoted verbatim as Kim Jinho sent them to Kiro, with an English gloss. The main page shows versions
the PM edited to spell out what the team decided and what it handed to AI; where the wording
differs, this page is the record. Outputs are summarized with their commits.

---

## 1. [09-23 14:31] Segment bars, from two screenshots

Attached: a Kakao Map route list and our route-choice screen.

> 첫번째 화면은 실제 카카오맵에서의 화면이고, 두번째는 우리 앱의 화면이야.<br>
> 보면, 시간이 정확하지 않을뿐더러, 카카오맵에서는 가로로 상세하게 도보, 버스, 도보 등으로 구분해놓는 반면 우리는 그런게 없어. 우리 앱에서도 이게 구현이 됐으면 좋겠어.<br>
> 버스는 마을버스, 시내버스 등에 따라 가로 선에 표현되는 버스의 색이 알맞게 변경돼야할 것이며, 도보는 카카오지도처럽 회색으로 하자. 지하철은 지하철 노선 색에 맞게 해주고.<br>
> 경로 선택 화면에서 "이동 시간만 실측값"이란 안내 상자는 삭제래.<br>
> 피그마에서 UI먼저 수정한 뒤, 구현까지 해줘.

(The first screen is Kakao Map, the second is ours. Our times are off, and Kakao splits each route
into walk, bus and walk segments; we want that too. Color bus segments by bus type, walking gray
like Kakao, subway by line color. Remove the "measured travel time only" box. Update Figma first,
then implement.)

- **Decided by the team:** the segment bars, their color rules, removing the box, Figma first
- **Handed to AI:** the Figma frames, the code and its tests
- **Output:** segment bars on the route cards and the box removed (`804bb43`), with four new test
  files: `RouteSegmentsTest`, `SegmentPaletteTest`, `NetworkDtoNullSafetyTest`, `test_segments.py`
- **Next decision:** at 15:48 the PM reviewed the result and set city-correct line colors (Busan
  vs Seoul line 1) and a navy border for the chosen route (section 5, "Arrival times", before)

## 2. [09-24 20:00] Arrival rule

> 하던 것부터 계속 하고, 아래 내용도 이어서 해.<br>
> 지금 우리 도착 판별 로직을<br>
> 목적지 geofence 진입<br>
> \+ 2분 이상 체류<br>
> = 목적지 영역 도착 추정<br>
> 이란 로직을 적용해줘. 지금의 로직도 가능한 부분에선 살려서, 도착 판별이 확실하게 되도록 해줘.

(Change the arrival rule to: entering the destination geofence + staying 2 minutes or more =
arrival. Keep what works in the current logic and make arrival detection reliable.) The same
message went on to ask for a home-address step at sign-up, a "집" (home) button and an admin view
of the database.

- **Decided by the team:** the rule, including the 2-minute dwell
- **Handed to AI:** the implementation and its tests
- **Output:** the dwell condition in `TripGeofence` with `TripGeofenceTest` extended (`ebd9569`).
  AI also added an exception without asking: if tracking ends while the user is inside the radius,
  the arrival is kept with its shorter dwell recorded (`finalizeArrival`). The code comment ties it
  to arrivals the old rule would have recorded

## 3. [09-28 13:13] Another agent's review of 0.9.0

The message began with the other agent's review, pasted in full: five "high" findings, five more,
and five parts confirmed working (not reproduced here).

> 다른 에이전트한테 우리 앱의 모순/개선점들을 분석해달랬더니 나온 내용이야. 한 번 쭉 검토해서, 먼저 고쳐야할 것들을 순서대로 나열해봐

(This is what another agent found when asked for contradictions and improvements in our app.
Review it and list what to fix first, in order.)

- **Handed to AI:** checking each finding against the code
- **Output (summarized):** each finding checked against `6f464b8` and put in order: ① "the
  fastest route" isn't the fastest across modes, flagged as needing a decision; ② the arrival state
  isn't kept; ③ "in transit" is lost when the service restarts; ④ the map pan jumps 2×; ⑤ a small
  pinch snaps a whole zoom level. The static-map counter (an infrastructure decision), a 96 MB
  bitmap risk, accessibility and two rare races were deferred with reasons. It closed by asking
  whether to start on ②–⑤ or decide ① first
- **Decided by the team:** the fixes were held while a handover document was written first (16:39).
  On 10-08 the team judged ① intended (`d20b620`); Park Junha fixed ② (`4362c51`); ③–⑤ are open

## 4. [09-30 17:39] Slope on ⑬-d

Attached: the Figma frame "13-d. 경로 선택 · 자전거".

> "경사도"가 현재 우리 API에서 제공되는 정보야?

(Is "slope" something our API currently provides?)

- **Handed to AI:** checking our code and Kakao's response
- **Output (excerpt, translated):** "No. Our server takes only `totalTime` and `totalDistance` from
  Kakao's response. Four live calls (Sillim Station → SNU) returned total and per-section distance
  and time, guidance and [x, y] points, with no elevation. The slope (1.2 / 0.8 / 0.6%) and
  bike-lane (72 / 84 / 62%) figures on 13-d are mockups." It then listed three options: drop the
  two cells, call all three route modes, or add external elevation data (DEM) and compute slope,
  a large job that gives estimates. It asked which to take
- **Decided by the team:** slope dropped from the design; the bike-lane cell stays empty
  (Design 2.2.8)

---

## 5. Prompt revisions, full text

### Live route: 09-25 14:18 → 19:35

Before, with a map screenshot:

> 경로를 고른 일정은 백그라운드에서 그 수단만 다시 조회해서 소요 시간만 새로 받는게 아니라, 추가로 사진1의 지도에서 가장 빠른 쪽도 표시해뒀으면 좋겠어. 이건 초록색으로 표시되게 하자.

(For events with a chosen route, don't just refresh that mode's travel time in the background;
also show the fastest one on the map in picture 1, in green.)

Output: a faster alternative as a green dotted line from the event's origin, also while on the way
(`7d90d90`, 0.7.0).

After, with a screenshot:

> 근데, 이 가장 빠른 경로는 유저가 이동 중일 때도 그냥 출발지에서 목적지까지의 가장 빠른 경로를 보여주고 있어.<br>
> 사실 이미 출발했을 경우에는 출발지에서부터 가장 빠른 경로를 보여주는건 무의미해, 유저희 현재 위치부터 도착지까지 가장 빠른 경로를 보여주는게 낫지.<br>
> 유저가 이동중일 땐, 실시간으로 위치를 파악해서 목적지까지 유저의 현재 위치부터 목적지까지 가장 빠른 경로를 표시하게 해주자. 그렇다고 진짜 실시간으로 계속 바뀌면 어지러우니까, 유저가 이동 중일 땐 1분에 한번씩 유저의 위치를 파악해서 API를 가지고 목적지까지 가장 빠른 경로를 다시 파악한 뒤, 지도에 표시하는걸로.<br>
> 너가 말햇듯 초록색은 별로인 것 같고, 보라색으로 하자. 점선 말고 그냥 선으로.

(It still shows the fastest route from the origin while the user is moving, which is meaningless
once they've left. While moving, find the user's position once a minute, get the fastest route from
there to the destination, and draw it. As you said, green isn't great; make it purple, a solid
line.)

Output: a route from the current position while moving, drawn purple and solid (`e72d2ae`); then a
refresh every minute with no distance condition (`9619903`, section 4).

### Arrival times at stops: 09-23 15:48 → 16:00

Before, with two screenshots:

> Render 재배포 했는데, 확인해봐.<br>
> 추가로, 카카오맵처럼 각 이동수단별로 상세 이동 루트 정보도 뜨게 추가해줘. 출발부터 각 체크포인트, 마지막으론 도착지점까지 쭉 보여야돼. 그리고 각 이동수단별로 해당하는 체크포인트까지의 도착 시작까지. 예를들면, 지하철은 #분#초뒤 도착, 버스는 #분#초뒤 도착. 로직을 잘 이해해보고, 카카오지도의 UI를 참고해서 만들어줘.<br>
> 그리고, 부산 1호선은 주황인데 서울1호선은 파랑으로 칠하는 문제도 그냥 넘기면 안되고, 우리 앱에서는 이것도 정확하게 반영되도록 해줘야돼.<br>
> 사진2에서는 우리가 선택하는 경로에는 주황색 점이 뜨는 것 같은데, 이것도 지우고 그냥 파란색 테두리를 사용해줘. 서울대 대표색 남색을 사용하면 좋아.<br>
> 이번에도 역시 작업은 피그마를 먼저 수정한 뒤, 실제 구현으로 넘어가줘.<br>
> 그리고, 테스트를 할때마다 전체 검증을 하면 너무 오래 걸려. 테스트는 영향을 받았을 파일들/기능들을 위주로 돌리는 걸로 하자. 전체 검증은 내가 지시할때만 하는걸로 하고.

(I redeployed Render; check it. Also add per-mode route details like Kakao Map, from the start
through each checkpoint to the destination, with the arrival time to each checkpoint, e.g. "subway
arrives in #m #s, bus arrives in #m #s". Busan line 1 is orange, not Seoul's blue; get that right.
Replace the orange dot on the chosen route with a blue border, SNU navy. Figma first again. And run
only the tests for affected files and features; a full check only when I ask.)

After, 12 minutes later, with two screenshots:

> 좋은데, 명확하게 할게 있어. 지금은 "#분 뒤"라고 뜨는게 사용자가 언제 타야하는지를 보여주고 있어. 이걸 원한게 아니라, 각 지하철 역이나 버스 정류장에 다음(+그 다음)의 지하철 / 버스의 도착 시간을 내줬으면 좋겠어.<br>
> 사진2를 보면 5511 옆에 8분56초가 있는데, 이건 사용자가 8분56초 뒤에 탄다가 아니라, 5511버스가 정류장에 8분56초 뒤에 도착한다는 뜻이잖아.<br>
> 이것부터 반영해서 피그마를 수정한 뒤, 개발로 넘어가줘

(Good, but one thing to clarify. "In # min" now shows when the user should board. I meant the
arrival time of the next train or bus, and the one after, at each station or stop. In picture 2,
"8:56" next to 5511 doesn't mean the user boards in 8 min 56 s; it means bus 5511 reaches the stop
in 8 min 56 s. Fix Figma for this first, then the code.)

Output: arrival times of the next two vehicles at each stop (`b655552`).
