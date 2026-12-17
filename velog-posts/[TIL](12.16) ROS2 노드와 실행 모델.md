<blockquote>
<p><strong>Today I Learned</strong>
<strong>2025.12.16</strong></p>
<p>이번 글은 ROS2의 Node와 실행 모델, 그리고 멀티 스레딩에 대해 적은 글이다.</p>
</blockquote>
<p>오늘은 ROS2에 대해 공부했던 것을 적어볼 것이다. 집에서 혼자 책도 보고 간단한 turtlebot 튜토리얼도 해봤지만 오늘은 근본적으로 ROS2의 topic에 한해서 python과 c++에서 쓰이는 코드 패턴을 적어볼 것이다. 추가로 node, publisher, subscriber, timer간 관계와 이 동작들이 callback으로 일어날 때 생기는 이벤트 구동 모델의 이해를 적어보고자 한다. 여기에는 튜토리얼을 할 때 내가 스스로 발견하지 못했던 멀티스레딩의 문제도 숨어있다.</p>
<h2 id="1-ros2-topic의-그래프">1. ROS2-Topic의 그래프</h2>
<p>우선 오늘은 Topic의 그래프를 그려보려고 한다. </p>
<div class="veb-image-layout veb-image-styled"><p><img alt="" src="https://velog.velcdn.com/images/indigochi1d/post/922a9f0a-cf94-4508-b732-3d47f02e0c7c/image.png" /></p><p class="veb-image-caption" style="text-align: center; font-size: 0.8125rem;">Topic 그래프</p></div>

<p>Topic이 맞는 상황과 아닌 상황을 구분해 두는 것이 중요하다.
Topic은 단방향 통신이다. 그래서 하드웨어 센서나 상태를 중앙에서 각 노드에게 방송하거나 할 때 사용된다. 이 상황이 아닌 것들은 Topic으로 사용해서는 안된다. 물론 단방향을 두번 써서 양방향으로 만들 수도 있겠으나 Service와 Action이 존재하기 때문에 굳이 필요없다.</p>
<p>그래서 위의 그래프를 한문장으로 해석해보자면 다음과 같다. </p>
<blockquote>
<p><code>lidar_node</code>는 발행자로서 어떤 이벤트가 생길 때마다 <code>/scan</code>이라는 Topic에 이벤트와 메시지를 발행하고 <code>/scan</code>을 구독하고 있는 구독자 노드들은 이 이벤트를 받아서 본인에게 정의된 일을 한다.</p>
</blockquote>
<p>이 때 메시지에는 형식이 있는데 그 표가 아래의 표이다.</p>
<table>
<thead>
<tr>
<th align="left">패키지</th>
<th align="left">대표 메시지</th>
<th align="left">용도</th>
</tr>
</thead>
<tbody><tr>
<td align="left"><code>std_msgs</code></td>
<td align="left"><code>String</code>, <code>Float64</code>, <code>Bool</code></td>
<td align="left">단순 값</td>
</tr>
<tr>
<td align="left"><code>geometry_msgs</code></td>
<td align="left"><code>Twist</code>, <code>Pose</code>, <code>Point</code></td>
<td align="left">속도,자세,위치</td>
</tr>
<tr>
<td align="left"><code>sensor_msgs</code></td>
<td align="left"><code>LaserScan</code>, <code>Image</code>, <code>Imu</code></td>
<td align="left">센서 데이터</td>
</tr>
<tr>
<td align="left"><code>nav_msgs</code></td>
<td align="left"><code>Odometry</code>, <code>Path</code></td>
<td align="left">주행 정보</td>
</tr>
</tbody></table>
<h2 id="2-topic의-개념을-실물로-써내보기">2. Topic의 개념을 실물로 써내보기</h2>
<p>위에서는 Topic의 개념을 그래프로 표현해봤다. 이제는 이 개념을 python과 c++로 각각 써내봐야겠다. 간단한 구조로서만 써내고 예외처리나 어떤 다른 기타사항들은 전부 쓰지 않을 것이다.</p>
<div class="veb-image-layout veb-image-styled"><p><img alt="" src="https://velog.velcdn.com/images/indigochi1d/post/7e7575c1-525b-48ca-a1ad-a6eac4dedbc0/image.png" /></p><p class="veb-image-caption" style="text-align: center; font-size: 0.8125rem;">아래의 코드는 이 그래프 구조를 구현한 것임</p></div>

<ol>
<li>Node를 상속한 클래스로 노드를 만들고 이름을 붙인다.</li>
<li><code>create_publisher</code>에 메시지 타입, 토픽 이름, 큐 깊이를 넣어서 이 노드가 발행자라는 걸 정한다.</li>
<li><code>create_timer</code>로 타이머를 등록하면 정해진 주기마다 메시지를 만들어서 <code>publish()</code>로 내보낸다.</li>
<li>logger로 노드 상태를 터미널에 찍는다.</li>
<li>발행된 메시지는 토픽(<code>/cmd_vel</code>)을 타고 간다.</li>
<li>그 토픽을 구독하는 노드가 메시지를 받는다.</li>
<li>구독 노드는 <code>create_subscription</code>에 메시지 타입, 토픽 이름, 콜백, 큐 깊이를 넣어서 만든다. 메시지가 도착하면 ROS2가 데이터를 Twist(메시지형식)로 풀어서 콜백의 <code>msg</code>로 넘겨준다.</li>
<li>콜백 안에서 <code>msg.linear.x</code>처럼 값을 바로 꺼내 쓰고, 콜백에 정의해 둔 일을 수행한다.</li>
</ol>
<p>결국 순서는 <strong>노드 생성 → 발행자/구독자 등록 → 콜백 등록 → spin</strong>이다. 실제 일은 발행 쪽에선 타이머 콜백이, 구독 쪽에선 구독 콜백이 한다.</p>
<p>또한, ROS2 노드는 위에서 아래로 한 번 돌고 끝나는 프로그램이 아니다. &quot;이런 일이 생기면 이 함수 불러줘&quot;라고 미리 등록해 두는 이벤트 구동 방식이다. 발행자의 <code>tick()</code>은 타이머가 울리면, 구독자의 <code>on_cmd()</code>는 메시지가 오면 불린다. 이걸 실제로 불러주는 게 <code>spin()</code> 안의 executor라서, <code>spin()</code>을 안 부르면 타이머도 구독도 아무것도 안 한다. 등록만 해놓고 아무도 전화를 안 받는 셈이다(?).</p>
<p>그리고 executor는 기본적으로 콜백을 하나씩 차례로 실행한다. 콜백 하나가 오래 걸리면 뒤의 메시지가 밀리고, 그사이 큐가 차서 오래된 메시지부터 버려진다. 실습에서 <code>time.sleep(0.3)</code>을 넣었을 때 메시지가 빠진 게 이거였다. 그래서 구독 콜백은 값만 저장하고 빠르게 끝내고, 무거운 계산은 따로 타이머 콜백에서 하는 게 기본 패턴이다.</p>
<h4 id="발행자-노드">발행자 노드</h4>
<pre><code class="language-python">## Python

import rclpy
from rclpy.node import Node
from geometry_msgs.msg import Twist

class VelocityPublisher(Node):
    def __init__(self):
        super().__init__('velocity_publisher')      # 노드 이름
        # 발행자 생성: (메시지타입, 토픽명, 큐깊이)
        self.pub = self.create_publisher(Twist, '/cmd_vel', 10)
        # 0.05초(20Hz)마다 tick 호출
        self.timer = self.create_timer(0.05, self.tick)
        self.get_logger().info('발행 시작')

    def tick(self):
        msg = Twist()
        msg.linear.x = 0.2      # 0.2 m/s 전진
        msg.angular.z = 0.1     # 약간 회전
        self.pub.publish(msg)

def main():
    rclpy.init()
    node = VelocityPublisher()
    rclpy.spin(node)            # 콜백이 돌기 시작
    rclpy.shutdown()

if __name__ == '__main__':
    main()
</code></pre>
<pre><code class="language-cpp">// c++

#include &quot;rclcpp/rclcpp.hpp&quot;
#include &quot;geometry_msgs/msg/twist.hpp&quot;
using namespace std::chrono_literals;

class VelocityPublisher : public rclcpp::Node {
public:
    VelocityPublisher() : Node(&quot;velocity_publisher&quot;) {
        pub_ = create_publisher&lt;geometry_msgs::msg::Twist&gt;(&quot;/cmd_vel&quot;, 10);
        timer_ = create_wall_timer(50ms, [this]{ tick(); });
    }
private:
    void tick() {
        geometry_msgs::msg::Twist msg;
        msg.linear.x = 0.2;
        pub_-&gt;publish(msg);
    }
    rclcpp::Publisher&lt;geometry_msgs::msg::Twist&gt;::SharedPtr pub_;
    rclcpp::TimerBase::SharedPtr timer_;
};

int main(int argc, char** argv) {
    rclcpp::init(argc, argv);
    rclcpp::spin(std::make_shared&lt;VelocityPublisher&gt;());  // shared_ptr!
    rclcpp::shutdown();
}</code></pre>
<h4 id="구독자-노드">구독자 노드</h4>
<pre><code class="language-python">import rclpy
from rclpy.node import Node
from geometry_msgs.msg import Twist

class VelocitySubscriber(Node):
    def __init__(self):
        super().__init__('velocity_subscriber')
        # 구독자 생성: (메시지타입, 토픽명, 콜백, 큐깊이)
        self.sub = self.create_subscription(
            Twist, '/cmd_vel', self.on_cmd, 10)

    def on_cmd(self, msg):       # 메시지가 올 때마다 호출
        self.get_logger().info(
            f'받음: 전진 {msg.linear.x:.2f} m/s, 회전 {msg.angular.z:.2f} rad/s')

def main():
    rclpy.init()
    rclpy.spin(VelocitySubscriber())
    rclpy.shutdown()</code></pre>
<h2 id="3-단일-스레드의-한계">3. 단일 스레드의 한계</h2>
<p>상황을 하나 정해놓고 시작해보자. 서빙 로봇에 카메라 인식 콜백과 제어 콜백, 두 개가 한 노드에 있다. 카메라 인식은 이미지 한 장 처리하는 데 80ms가 걸리고, 제어 타이머는 20ms마다, 그러니까 초당 50번 돌고 싶어 한다.</p>
<p>이걸 그냥 <code>rclpy.spin(node)</code>로 돌리면 따로 지정을 안 했으니 <code>SingleThreadedExecutor</code>가 쓰인다. 이름 그대로 스레드 하나에서 콜백을 한 번에 하나씩만 실행한다.</p>
<pre><code class="language-python">rclpy.spin(node)   # 기본: SingleThreadedExecutor</code></pre>
<p>문제는 카메라 인식 콜백이 먼저 시작하는 순간이다. 그 80ms 동안 하나뿐인 스레드를 인식이 붙잡고 있으니, 제어 타이머가 <span style="color: #fa5252;">&quot;나 지금 돌아야 되는데&quot;</span> 하고 준비가 돼 있어도 실행을 못 하고 기다린다. 20ms마다 돌아야 하는 애가 80ms를 통째로 못 도는 거니까 제어 기회가 대충 4번 정도 밀린다. 여기서 <code>create_timer(0.02, ...)</code>의 0.02는 <strong>목표</strong>일 뿐이고 20ms마다 실행된다는 보장이 아니다. 결국 제어 주기가 들쭉날쭉해지고 로봇이 버벅인다.</p>
<p>스레드가 하나라서 생기는 문제니까, 답은 간단해 보인다. 스레드를 늘리면 될 거 같았다. c++과 python은 멀티 스레드를 지원하니까!</p>
<h2 id="4-멀티스레드-executor와-callback-그룹">4. 멀티스레드 executor와 callback 그룹</h2>
<p>그래서 <code>MultiThreadedExecutor</code>로 바꿨다. 스레드 풀을 두고 여러 콜백을 동시에 돌릴 수 있게 해주는 executor다.</p>
<pre><code class="language-python">from rclpy.executors import MultiThreadedExecutor

executor = MultiThreadedExecutor(num_threads=4)
executor.add_node(node)
executor.spin()</code></pre>
<p>스레드가 4개니까 이제 인식이 하나 잡고 있어도 제어는 남은 스레드에서 돌겠지? 했는데 여전히 늦다. <del>속았다</del></p>
<p>이유는 callback 그룹이다. 같은 노드에서 그룹을 따로 지정하지 않은 콜백들은 전부 노드의 기본 그룹에 들어가는데, 이 기본 그룹이 <code>MutuallyExclusive</code>(ME)다. ME 그룹은 그룹 안의 콜백을 <strong>한 번에 하나만</strong> 실행하도록 제한한다. 그래서 스레드가 3개나 놀고 있어도 제어 콜백은 인식 콜백과 같은 ME 그룹이라 인식이 끝날 때까지 기다린다. 스레드는 늘렸는데 콜백들은 여전히 한 줄로 서 있는 거다.</p>
<p>그럼 줄을 두 개로 나누면 된다. ME 그룹은 같은 그룹 안에서만 하나씩이고, <strong>서로 다른 그룹끼리는 동시에 실행될 수 있다.</strong> 그래서 인식과 제어를 각각 다른 그룹에 넣어주는 것, 이게 callback 그룹 분리다.</p>
<pre><code class="language-python">from rclpy.callback_groups import MutuallyExclusiveCallbackGroup

self.camera_group = MutuallyExclusiveCallbackGroup()
self.ctrl_group = MutuallyExclusiveCallbackGroup()

self.sub = self.create_subscription(
    Image, &quot;/camera&quot;, self.on_image, 10,
    callback_group=self.camera_group)

self.timer = self.create_timer(
    0.02, self.control,
    callback_group=self.ctrl_group)</code></pre>
<p>이제 인식이 한 스레드에서 80ms를 쓰는 동안에도 제어는 다른 그룹이니까 남는 스레드에서 제 주기대로 돈다. 예제를 만들어 실측(0.5초짜리 scan 작업, 50ms 제어 타이머)을 해보면 차이가 확실했다.</p>
<ol>
<li>Single: 최대 제어 간격 530.45ms</li>
<li>Multi + 기본 그룹: 520.18ms</li>
<li>Multi + 그룹 분리: 65.54ms</li>
</ol>
<p>2번을 보면 스레드만 늘리고 그룹을 안 나누면 Single이랑 거의 똑같다. 멀티스레드 executor는 동시에 돌 수 있는 <strong>자리</strong>를 만들어 주는 거고, 실제로 동시에 돌게 해주는 건 그룹 분리다.</p>
<h2 id="정리">정리</h2>
<ol>
<li>ROS2의 토픽은 단방향 통신이고 publisher와 subscriber로 나뉜다.</li>
<li>토픽의 그래프를 적어내고 코드의 구조와 설계를 적어보았다.</li>
<li>ROS2가 싱글 스레드로 할 수 없는 이유와 멀티스레드를 비롯해 콜백그룹의 분리는 중요하다.</li>
</ol>