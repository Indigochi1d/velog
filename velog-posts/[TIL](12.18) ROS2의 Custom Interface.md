<blockquote>
<p><strong>Today I Learned</strong>
<strong>2025.12.18</strong></p>
<p>이번 글은 ROS2의 커스텀 인터페이스에 대해 적은 글이다.</p>
</blockquote>
<p>오늘은 ROS2의 Custom Interface에 대해 체감했던 것을 적을 예정이다. 소프트웨어 개발에서 가장 중요하게 생각해야될 건 <span style="background-color: #fff3bf; color: #212529;">데이터 교환</span>이다. </p>
<h2 id="1-인터페이스란-데이터의-이목구비">1. 인터페이스란 데이터의 이목구비</h2>
<p>데이터 교환은 소프트웨어 개발의 목적이자 전부다. 교환을 얼마나 효율적으로, 간편하게, 원활하게 할건지는 그 문제상황과 컴퓨팅 자원 보유 상황등에 맞게 해결방식이 계속 다르다. 데이터 교환은 가장 중요한데 이 때 데이터의 와꾸를 정하는 것을 인터페이스라고 한다.</p>
<pre><code class="language-typescript">//typescript
interface RobotNode {
  name: string;
  port: number;          
  ids: string[];    
  start(): void;         
}</code></pre>
<p>위의 코드는 내가 제일 잘하고 익숙한 Typescript이다. 인터페이스란 제목에 써놓았듯이 데이터의 이목구비이다. 인간은 이목구비가 있다는 건 사실이다. 물론 사람마다 이목구비가 다르게 생겼기 때문에 구현체가 차은우일지, 평범한 사람일지는 그 사람의 구체적인 형상에 달렸다. </p>
<h2 id="2-ros2의-인터페이스">2. ROS2의 인터페이스</h2>
<p>인터페이스는 사전적 정의상 객체, 함수, 클래스가 따라야할 구조를 정해두는 계약이다. 필자는 이전 글들에서부터 계속 <code>Topic</code>, <code>Service</code>, <code>Action</code>을 다루어왔고 이것은 통신 방식이다. 그럼 통신의 주인공인 데이터의 와꾸, 인터페이스가 이 통신 채널 사이에서 통행한다고 생각하면 이해가 쉽다.</p>
<p><img alt="" src="https://velog.velcdn.com/images/indigochi1d/post/717423a0-6fa9-44b7-beb9-aea8d5bcb003/image.png" /></p>
<h2 id="3-ros2의-custom-interface">3. ROS2의 Custom Interface</h2>
<p>오늘의 주 내용인 Custom Interface다. 개발을 하다보면 상속받아 쓰거나 implement해가며 인터페이스를 쓰는 경우가 많다. 하지만 ROS2에서 기존 표준 메시지만으로는 내 로봇이 주고받는 데이터를 제대로 표현할 수 없을 때 만든다.</p>
<p>이 때 크게 세가지로 커스텀 인터페이스를 만들 수 있다.
바로 <code>*.action</code>, <code>*.srv</code>,<code>.msg</code> 이다. 각각 Action 인터페이스, Service 인터페이스, Topic 인터페이스로서 자주 쓰인다.</p>
<h3 id="interface-topic">Interface: Topic</h3>
<p>Topic에서는 위아래 구분 없이 필드만 나열한다. 단방향으로 통행하기 때문이다.</p>
<pre><code>string name
int32 id
float64 battery</code></pre><h3 id="interface-service">Interface: Service</h3>
<p><code>---</code> 를 기준으로 위가 요청이고 아래가 응답이다.</p>
<pre><code>float64 speed      # Request: 설정할 속도
---
bool success       # Response: 성공 여부
string message</code></pre><h3 id="interface-action">Interface: Action</h3>
<p>액션은 이전 글에서도 설명해둔 것 처럼 3개의 서비스와 2개의 토픽을 가진다.
그래서 ROS2는 <code>.action</code> 인터페이스를 아래와 같이 정의하며 사용한다</p>
<pre><code>float64 x          # Goal: 목표 좌표
float64 y
---
bool success       # Result: 최종 결과
---
float64 distance_left  # Feedback: 진행 상황 (남은 거리)</code></pre><p><code>---</code> 로 구역을 나누면서 Goal, Result, Feedback의 계약을 써낸다.</p>
<h2 id="4-커스텀-인터페이스가-python-패키지에-들어가기까지">4. 커스텀 인터페이스가 Python 패키지에 들어가기까지</h2>
<p><img alt="" src="https://velog.velcdn.com/images/indigochi1d/post/1d0ea123-57c7-4efd-aceb-6e887f47fb81/image.png" /></p>
<p>그럼 이제 이 커스텀 인터페이스를 실제로 import 해서 쓸 수 있도록 만들어놔야한다. 지금은 그냥 <code>.action</code>, <code>.srv</code> 와 같은 파일일뿐이기 때문이다. 
커스텀 인터페이스가 사용가능한 패키지가 되는 과정은 위 그림과 같다. <code>my_interfaces</code> 는 커스텀 인터페이스가 담긴 (필자가 정한)폴더의 이름이고 이 폴더와 그걸 쓰는 Python 패키지 <code>py_pub</code> 두 개만 있으면 된다.</p>
<p>순서는 다음과 같다. 그림을 줄글로 풀어낸 것이니 참고해서 봐주시길!</p>
<ol>
<li><code>my_interfaces/msg/Obstacle.msg</code>에 데이터의 와꾸를 정의한다.</li>
<li><code>CMakeLists.txt</code>와 <code>package.xml</code>에 &quot;이 파일로 코드 만들어줘&quot;라고 <code>rosidl</code> 생성 규칙을 등록한다. 코드 생성이 CMake 빌드에서 일어나기 때문에 이 패키지는 Python에서 쓸 거라도 <code>ament_cmake</code>로 만들어야 한다.</li>
<li><code>colcon build</code>를 하면 <code>rosidl</code>이 <code>.msg</code>를 읽고 Python 클래스 <code>Obstacle</code>을 만들어 <code>install/</code> 아래에 넣는다.</li>
<li><code>source install/setup.bash</code>를 해야 Python이 이 생성된 모듈을 찾을 수 있다.</li>
<li>이제 <code>py_pub</code>에서 <code>from my_interfaces.msg import Obstacle</code>로 가져다 쓰면 된다.</li>
</ol>
<p>그리고 점선으로 그린 부분이 하나 있는데, <code>py_pub</code>의 <code>package.xml</code>에 <code>&lt;depend&gt;my_interfaces&lt;/depend&gt;</code>를 적어두는 거다. 이걸 적어야 colcon이 &quot;아 이거 먼저 빌드해야 되는구나&quot; 하고 <code>my_interfaces</code>를 먼저 빌드한다. 안 적으면 아직 만들어지지도 않은 클래스를 import하려다가 터질 수 있다.</p>
<p>인터페이스를 굳이 별도 패키지로 빼는 이유도 여기 있다. 정의만 따로 있으니까 Python 노드든 C++ 노드든 이 와꾸만 공유하고 서로의 구현에는 의존하지 않는다. 실제로 <code>rosidl</code>은 같은 <code>.msg</code> 하나로 C++ 헤더도 같이 만들어준다.</p>
<h2 id="정리">정리</h2>
<ol>
<li>인터페이스는 통신 채널을 오가는 데이터의 와꾸(이목구비)이고, ROS2에서는 <code>.msg</code>, <code>.srv</code>, <code>.action</code>으로 정의한다.</li>
<li>커스텀 인터페이스는 <code>ament_cmake</code> 전용 패키지에 정의하고 <code>rosidl</code> 생성 규칙을 등록한 뒤 빌드하면 Python 클래스가 생성된다.</li>
<li>쓰는 쪽 패키지는 <code>&lt;depend&gt;</code>로 의존성을 선언하고, <code>source</code> 후 import해서 쓴다.</li>
</ol>