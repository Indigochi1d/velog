<blockquote>
<p><strong>Today I Learned</strong>
<strong>2025.12.21</strong></p>
<p>이번 글은 ROS2의 QoS와 분산시스템 DDS에 대해 적은 글이다.</p>
</blockquote>
<p>오늘은 ROS2의 QoS와 분산시스템 DDS에 대해 공부했던 것을 적어볼 것이다. QoS가 왜 필요한지 어떤 상황에서 사용되기 위해 존재하는지, 그리고 최종적으로 무엇을 할 수 있는지에 대해 적어볼 것이다. 그리고 DDS라고 불리는 분산시스템이 왜 필요한지, ROS1과 ROS2는 어떻게 달라졌는지에 대해 같이 적어보겠다.</p>
<h2>1. roscore가 사라지고 DDS</h2>
<p><img alt="![](이미지 URL)
" src="https://velog.velcdn.com/images/indigochi1d/post/05762f73-2e29-4798-ac27-38161d11cda2/image.png" />
ROS1에는 <code>roscore</code>라는 마스터 노드가 있었다. 노드가 뜨면 먼저 마스터한테 &quot;나 이 토픽 발행해요&quot;라고 등록하고, 구독자도 마스터한테 물어봐서 발행자를 찾은 다음에 서로 연결했다. 중개소가 하나 있는 구조다. 문제는 이 중개소가 죽으면 새 노드끼리는 서로를 찾을 방법이 없다는 거다. 여러 대의 로봇이나 불안정한 무선 네트워크 환경에서는 꽤 치명적이다. </p>
<p>ROS2는 여기서 마스터를 없애고 통신을 <strong>DDS(Data Distribution Service)</strong> 라는 분산 미들웨어에 맡겼다. DDS에서는 노드들이 네트워크에 &quot;ㅎㅇ나 여기 있어&quot; 하고 스스로 알리고 서로를 직접 발견한다 <strong>(discovery)</strong> . 중앙에 누가 없어도 되니까 하나가 죽어도 나머지는 계속 돈다. 그리고 ROS2는 DDS를 바로 쓰는 게 아니라 RMW라는 층을 하나 끼워서, 밑에 깔린 DDS 구현체를 바꿔 끼울 수 있게 해뒀다.</p>
<p>참고로 같은 네트워크에 여러 팀이 있으면 서로의 노드가 다 보여서 섞여버리는데, 이때 쓰는 게 <code>ROS_DOMAIN_ID</code>다. 같은 도메인 번호끼리만 서로를 발견한다. 실습에서 양쪽 터미널의 DOMAIN을 같게 맞추라고 한 게 이거였다.</p>
<p>그리고 DDS가 가져온 제일 큰 선물이 바로 QoS다.</p>
<h2>2. QoS는 왜 필요한가</h2>
<p>QoS(Quality of Service)는 데이터를 <strong>어떻게</strong> 보낼지에 대한 설정이다. 이게 왜 필요하냐면 토픽마다 데이터의 성격이 다르기 때문이다.</p>
<ol>
<li>라이다 스캔 같은 센서 데이터는 초당 수십 번 오니까 하나 빠져도 다음 거 쓰면 된다. 재전송하느라 늦게 오는 옛날 데이터보다 <strong>최신성</strong>이 중요하다.</li>
<li><code>cmd_vel</code> 같은 명령은 하나 빠지면 로봇이 이상하게 움직이니까 <strong>확실하게</strong> 도착해야 한다.</li>
<li>지도처럼 한 번 발행하고 끝나는 데이터는 <strong>늦게 접속한 노드도</strong> 받을 수 있어야 한다.</li>
</ol>
<p>이걸 하나의 방식으로 다 보낼 수는 없으니까, 토픽마다 성격에 맞게 고르라고 있는 게 QoS다. 코드로는 <code>QoSProfile</code>을 만들어서 발행자나 구독자를 만들 때 넘겨준다.</p>
<pre><code class="language-python">from rclpy.qos import QoSProfile, ReliabilityPolicy, HistoryPolicy

sensor_qos = QoSProfile(
    reliability=ReliabilityPolicy.BEST_EFFORT,   # 재전송 안 함
    history=HistoryPolicy.KEEP_LAST,
    depth=5)                                     # 최근 5개까지만 쌓음

self.pub = self.create_publisher(String, '/ch13/scan_summary', sensor_qos)
</code></pre>
<p><code>BEST_EFFORT</code>는 일단 보내고 못 받으면 에잇- 버려하고 버리는 식이고, <code>RELIABLE</code>은 받았는지 확인하고 빠지면 다시 보낸다. <code>depth</code>는 쌓아둘 큐의 크기인데, 유실을 막아주는 장치가 아니라 쌓이면 뭘 버릴지 정하는 설정이다.</p>
<p>그럼 아래의 경우는 어떨까?</p>
<pre><code class="language-python"># 발행자: BEST_EFFORT
# 구독자: RELIABLE
sub_qos = QoSProfile(reliability=ReliabilityPolicy.RELIABLE, depth=5)
self.sub = self.create_subscription(String, '/ch13/scan_summary', self.on_scan, sub_qos)
</code></pre>
<p>토픽 이름도 같고 타입도 같은데 <strong>한 건도 안 온다.</strong> </p>
<p>이유는 QoS의 호환성 규칙이 &quot;같아야 연결된다&quot;가 아니라 <strong>&quot;구독자의 요구가 발행자의 제안보다 엄격하면 연결 안 된다&quot;</strong> 이기 때문이다. 구독자는 확실한 것을 요구하는데 발행자는 못 받으면 어때 라는 식의 제안을 안 하니까 거래가 성립이 안 되는 거다. 반대로 발행자가 <code>RELIABLE</code>이고 구독자가 <code>BEST_EFFORT</code>면 요구가 더 느슨하니까 연결된다.</p>
<table>
<thead>
<tr>
<th>발행자</th>
<th>구독자</th>
<th>연결</th>
</tr>
</thead>
<tbody><tr>
<td>best_effort</td>
<td>best_effort</td>
<td>O</td>
</tr>
<tr>
<td>best_effort</td>
<td>reliable</td>
<td>X</td>
</tr>
<tr>
<td>reliable</td>
<td>best_effort</td>
<td>O</td>
</tr>
<tr>
<td>reliable</td>
<td>reliable</td>
<td>O</td>
</tr>
</tbody></table>
<p>이게 무서운 게 에러가 나는 것도 아니고 그냥 조용히 안 온다는 거다. 그래서 <code>ros2 topic info /토픽 --verbose</code>로 양쪽 Reliability를 직접 확인하거나, 구독자에 incompatible QoS 이벤트 콜백을 달아서 &quot;연결이 막혔다&quot;는 사건 자체를 받아야 원인을 알 수 있다. 연결이 막히면 수신 콜백은 아예 안 불리기 때문이다.</p>
<h2>3. 늦게 온 구독자와 조용해진 발행자</h2>
<p>QoS로 할 수 있는 게 Reliability만 있는 건 아니다. 
먼저 <strong>Durability</strong>다. 지도 상태를 한 번 발행하고 노드는 켜둔 채로, 구독자를 나중에 띄우면 어떻게 될까?</p>
<pre><code class="language-python">from rclpy.qos import DurabilityPolicy

map_qos = QoSProfile(
    reliability=ReliabilityPolicy.RELIABLE,
    durability=DurabilityPolicy.TRANSIENT_LOCAL,  # 발행자가 보관
    depth=1)                                      # 최신 1건만
</code></pre>
<p>기본값인 <code>VOLATILE</code> 구독자는 연결은 되지만 접속하기 전에 나간 메시지는 못 받는다. 반면 <code>TRANSIENT_LOCAL</code>이면 발행자가 최근 메시지를 <code>depth</code>만큼 들고 있다가 늦게 온 구독자한테 건네준다. 여기서 포인트는 <strong>보관하는 주체가 발행자</strong>라는 거다. 발행하고 바로 노드를 끄면 건네줄 사람이 없어서 못 받는다. 그래서 발행 후 노드 유지가 설계의 일부다. 그리고 여기도 <strong>발행자 &lt; 구독자</strong> 규칙이 똑같이 적용돼서, 발행자가 <code>VOLATILE</code>인데 구독자가 <code>TRANSIENT_LOCAL</code>을 요구하면 연결 자체가 안 된다.</p>
<p>다음은 <strong>Deadline</strong>이다. 발행자가 죽은 건 아닌데 갑자기 발행을 멈추면, 구독자 입장에서는 그냥 메시지가 안 오는 거라 수신 콜백으로는 알 방법이 없다. 침묵은 콜백을 안 부르니까.</p>
<pre><code class="language-python">from rclpy.duration import Duration
from rclpy.qos_event import SubscriptionEventCallbacks

qos = QoSProfile(depth=10, deadline=Duration(seconds=0.5))
events = SubscriptionEventCallbacks(deadline=self.on_deadline_missed)
self.sub = self.create_subscription(
    String, '/ch13/heartbeat', self.on_beat, qos, event_callbacks=events)
</code></pre>
<p>예를 들어, <code>deadline</code>을 0.5초로 걸어두면 0.5초 안에 새 메시지가 안 올 때마다 <code>on_deadline_missed</code>가 불린다. 혼자해본 실행에서는 0.2초마다 ping을 보내다가 3초 뒤에 멈추게 했는데, 마지막 수신 뒤 0.5초쯤부터 <code>DEADLINE_MISSED</code>가 계속 찍혔다. 로봇에서 센서나 다른 노드가 살아는 있는데 일을 안 하는 상황을 잡아내는 워치독으로 쓰기 딱이라고 생각했다. 대신 deadline을 발행 주기에 너무 가깝게 잡으면 정상 상황에서도 울리니까 여유를 둬야 한다.</p>
<p>결국 QoS 설계는 토픽마다 <strong>이 데이터는 최신성이 중요한가, 확실성이 중요한가, 늦게 와도 받아야 하는가를 묻고 거기에 맞춰 고르는 거다</strong>. 오늘 공부한 예로는 센서 스캔은 <code>BEST_EFFORT</code>, 속도 명령은 <code>RELIABLE</code>, 지도는 <code>RELIABLE</code> + <code>TRANSIENT_LOCAL</code> 같은 식이다.</p>
<h2>정리</h2>
<ol>
<li>ROS2는 ROS1의 중앙 마스터(roscore) 대신 DDS를 써서 노드끼리 스스로 발견하고 통신하며, <code>ROS_DOMAIN_ID</code>로 통신 범위를 나눈다.</li>
<li>QoS는 토픽마다 데이터 성격(최신성, 확실성, 늦은 접속)에 맞게 전송 방식을 고르는 설정이고, 구독자의 요구가 발행자의 제안보다 엄격하면 에러 없이 조용히 연결이 안 된다.</li>
<li>Durability(<code>TRANSIENT_LOCAL</code>)로 늦게 온 구독자에게 상태를 건네주고, Deadline으로 발행자의 침묵을 감지할 수 있다.</li>
</ol>