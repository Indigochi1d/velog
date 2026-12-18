<blockquote>
<p><strong>Today I Learned</strong>
<strong>2025.12.17</strong></p>
<p>이번 글은 ROS2의 Service와 Action에 대해 적은 글이다.</p>
</blockquote>
<p>오늘은 Service와 Action에 대해 공부했던 것을 적어볼 것이다. Topic과 달리 양방향인 이 녀석들을 공부하며 봤던 구조, 특징들을 정리하는 글이 될 것 같다. 쓸 수 있는 시간이 별로 없어서 빠르게 적어봐야겠다!!</p>
<h2 id="1-ros2의-service">1. ROS2의 Service</h2>
<p><img alt="" src="https://velog.velcdn.com/images/indigochi1d/post/4b3f2dad-6ae0-4893-90ab-5dc7e9309a43/image.png" />
Service는 간단하다. 양방향 통신으로서 Client의 요청이 있으면 Server는 응답한다. 이 때 당연하게도 async-non blocking 방식으로 통신한다. 그래야만 기다리는 동안 노드가 멈추지 않는다. 서버가 언제 응답할지 모르는데 그 자리에서 기다리면, 그동안 제어나 센서 같은 다른 중요 callback이 실행되지 못할 수 있다.
이 때 <code>future</code>라는 개념이 사용된다. JS에서의 Promise와 같은 개념이다. 
간단하게 설명해보자면 <code>future</code>는 &quot;ㅇㅋ 일단 받았으. 결과는 다 되고 다음에 알려줄게~&quot; 라고 생각하면 편하다.</p>
<h2 id="2-ros2의-action">2. ROS2의 Action</h2>
<p><img alt="" src="https://velog.velcdn.com/images/indigochi1d/post/841b0422-4df0-4f80-aa2f-4b374cefa265/image.png" /></p>
<p>Action은 3개의 Service와 2개의 Topic으로 이루어져 있다. Goal을 보내고(Service), 결과를 받고(Service), 취소하는(Service) 통로 세 개와 진행 상황(Feedback Topic), 상태(Status Topic)를 흘려보내는 통로 두 개다. 오래 걸리는 일을 시키면서 중간 상황도 보고 멈출 수도 있게 만든 구조다.</p>
<p>개념은 이 정도면 되고, 여기서부터는 실제로 코드를 짤 때 머릿속에서 어떤 블럭을 어떤 순서로 쌓아야 하는지를 정리해 보려고 한다. 빌드 → 서버 → 클라이언트 순서다.</p>
<h2 id="3-action-파일이-파이썬-클래스가-되기까지">3. .action 파일이 파이썬 클래스가 되기까지</h2>
<p><strong>1. 인터페이스 패키지를 만든다.</strong>
<code>.action</code>으로 코드를 생성하려면 CMake 빌드가 필요해서, 파이썬 프로젝트여도 이 패키지는 <code>ament_cmake</code>로 만든다.</p>
<p><strong>2. <code>action/Fibonacci.action</code>을 쓴다.</strong>
<code>---</code>로 Goal, Result, Feedback 세 칸을 나눈다. 순서가 정해져 있다.</p>
<pre><code class="language-text">int32 order                 # Goal
---
int32[] sequence            # Result
---
int32[] partial_sequence    # Feedback</code></pre>
<p><strong>3. <code>CMakeLists.txt</code>에 생성 규칙을 등록한다.</strong></p>
<pre><code class="language-cmake">find_package(rosidl_default_generators REQUIRED)
rosidl_generate_interfaces(${PROJECT_NAME} &quot;action/Fibonacci.action&quot;)</code></pre>
<p><strong>4. <code>package.xml</code>에 생성기와 런타임 의존성을 적는다.</strong></p>
<pre><code class="language-xml">&lt;buildtool_depend&gt;rosidl_default_generators&lt;/buildtool_depend&gt;
&lt;exec_depend&gt;rosidl_default_runtime&lt;/exec_depend&gt;
&lt;depend&gt;action_msgs&lt;/depend&gt;
&lt;member_of_group&gt;rosidl_interface_packages&lt;/member_of_group&gt;</code></pre>
<p><strong>5. 노드 패키지(<code>ament_python</code>)에서 의존성과 실행 파일을 등록한다.</strong>
<code>package.xml</code>에는 <code>&lt;depend&gt;my_interfaces&lt;/depend&gt;</code>를 넣고, <code>setup.py</code>에는 서버와 클라이언트를 등록한다.</p>
<pre><code class="language-python">entry_points={
    'console_scripts': [
        'fib_server = my_action.fib_server:main',
        'fib_client = my_action.fib_client:main',
    ],
},</code></pre>
<p><strong>6. <code>colcon build</code>를 한다.</strong>
빌드하면서 <code>rosidl</code>이 <code>.action</code>을 읽고 <code>Fibonacci.Goal</code>, <code>Fibonacci.Result</code>, <code>Fibonacci.Feedback</code> 클래스를 만든다. 2장에서 말한 내부 Service, Topic 타입도 이때 같이 생긴다.</p>
<p><strong>7. <code>source</code> 하고 import해서 쓴다.</strong></p>
<pre><code class="language-bash">source install/setup.bash</code></pre>
<pre><code class="language-python">from my_interfaces.action import Fibonacci</code></pre>
<h2 id="4-action-server의-블럭">4. Action Server의 블럭</h2>
<p><strong>1. ROS2 초기화</strong></p>
<pre><code class="language-python">rclpy.init()</code></pre>
<p><strong>2. Node를 상속한 서버 노드 인스턴스 생성</strong></p>
<pre><code class="language-python">class FibonacciServer(Node):
    def __init__(self):
        super().__init__('fibonacci_server')</code></pre>
<p><strong>3. 생성자에서 <code>ActionServer</code> 생성</strong>
타입, 이름, 그리고 콜백 세 개(execute, goal, cancel)를 넘긴다. callback 그룹은 7번 블럭이랑 같이 봐야 한다.</p>
<pre><code class="language-python">        self._server = ActionServer(
            self, Fibonacci, 'fibonacci',
            execute_callback=self.execute,
            goal_callback=self.on_goal,
            cancel_callback=self.on_cancel,
            callback_group=ReentrantCallbackGroup())</code></pre>
<p><strong>4. <code>goal_callback</code>: Goal을 받을지 정한다</strong>
Goal을 검사해서 <code>ACCEPT</code>나 <code>REJECT</code>를 돌려준다.</p>
<pre><code class="language-python">    def on_goal(self, goal):
        return GoalResponse.ACCEPT if goal.order &gt; 0 else GoalResponse.REJECT</code></pre>
<p><strong>5. <code>cancel_callback</code>: 취소를 받아들일지 정한다</strong></p>
<pre><code class="language-python">    def on_cancel(self, handle):
        return CancelResponse.ACCEPT</code></pre>
<p><strong>6. <code>execute</code>: 실제 일을 한다</strong>
서버의 본체다. 안에서 다시 네 단계로 나뉜다.</p>
<ol>
<li><code>handle.request</code>에서 Goal을 꺼낸다.</li>
<li>반복할 때마다 <code>handle.is_cancel_requested</code>를 확인하고, 취소 요청이 있으면 <code>handle.canceled()</code> 후 Result를 반환한다.</li>
<li>진행 상황을 Feedback으로 만들어 <code>handle.publish_feedback(fb)</code>로 보낸다.</li>
<li>다 끝나면 <code>handle.succeed()</code>를 부르고 <code>return result</code>로 돌려준다.</li>
</ol>
<pre><code class="language-python">    def execute(self, handle):
        order = handle.request.order                     # 6-1
        fb = Fibonacci.Feedback()
        fb.partial_sequence = [0, 1]

        for i in range(1, order):
            if handle.is_cancel_requested:               # 6-2
                handle.canceled()
                result = Fibonacci.Result()
                result.sequence = fb.partial_sequence
                return result

            fb.partial_sequence.append(
                fb.partial_sequence[i] + fb.partial_sequence[i - 1])
            handle.publish_feedback(fb)                  # 6-3
            time.sleep(0.5)

        handle.succeed()                                 # 6-4
        result = Fibonacci.Result()
        result.sequence = fb.partial_sequence
        return result</code></pre>
<p>6-4에서 <code>succeed()</code>랑 <code>return</code>을 둘 다 하는 게 포인트다. <code>succeed()</code>는 <strong>상태</strong>(성공)를 정하는 거고 <code>return</code>은 <strong>데이터</strong>(결과)를 돌려주는 거라서 둘은 별개다. 하나만 하면 안 된다.</p>
<p><strong>7. <code>MultiThreadedExecutor</code>에 붙여서 spin</strong>
<code>execute</code>는 오래 도는 콜백이다. 단일 스레드면 이게 도는 동안 5번 블럭의 취소 콜백이 실행될 틈이 없다. 그래서 멀티스레드 executor에 3번 블럭의 별도 그룹을 같이 써서, <code>execute</code> 중에도 취소가 돌 수 있게 한다.</p>
<pre><code class="language-python">    node = FibonacciServer()
    executor = MultiThreadedExecutor()
    executor.add_node(node)
    executor.spin()</code></pre>
<p><strong>8. 종료 처리</strong></p>
<pre><code class="language-python">    node.destroy_node()
    rclpy.shutdown()</code></pre>
<h2 id="5-action-client의-블럭">5. Action Client의 블럭</h2>
<p><strong>1. ROS2 초기화</strong></p>
<pre><code class="language-python">rclpy.init()</code></pre>
<p><strong>2. 클라이언트 노드 생성, 생성자에서 <code>ActionClient</code> 생성</strong>
서버랑 같은 타입, 같은 이름을 써야 연결된다.</p>
<pre><code class="language-python">class FibonacciClient(Node):
    def __init__(self):
        super().__init__('fibonacci_client')
        self._client = ActionClient(self, Fibonacci, 'fibonacci')</code></pre>
<p><strong>3. 서버가 뜰 때까지 대기</strong></p>
<pre><code class="language-python">node._client.wait_for_server()</code></pre>
<p><strong>4. Goal 생성</strong></p>
<pre><code class="language-python">goal = Fibonacci.Goal()
goal.order = 8</code></pre>
<p><strong>5. Goal 전송, 피드백 콜백 등록</strong>
<code>send_goal_async()</code>는 Future를 돌려준다. 피드백 콜백은 이 시점에 같이 등록한다.</p>
<pre><code class="language-python">goal_future = node._client.send_goal_async(
    goal, feedback_callback=on_feedback)

def on_feedback(msg):
    print(list(msg.feedback.partial_sequence))</code></pre>
<p><strong>6. Goal Future 완료 대기 → <code>ClientGoalHandle</code> 획득</strong>
Future가 끝나면 <code>ClientGoalHandle</code>이 나온다. <code>accepted</code>로 서버가 받아줬는지 확인한다.</p>
<pre><code class="language-python">rclpy.spin_until_future_complete(node, goal_future)
handle = goal_future.result()
if not handle.accepted:
    print('Goal 거절됨')</code></pre>
<p><strong>7. 결과 요청</strong>
이것도 Future를 하나 더 돌려준다. Future가 두 번 나오는 이유가 이거다. 하나는 &quot;받았어?&quot;, 하나는 &quot;다 했어?&quot;다.</p>
<pre><code class="language-python">result_future = handle.get_result_async()</code></pre>
<p><strong>8. (선택) 취소</strong>
취소하고 싶으면 6번에서 받은 handle로 요청한다. 응답의 <code>return_code</code>와 <code>goals_canceling</code>으로 취소가 접수됐는지 본다.</p>
<pre><code class="language-python">cancel_future = handle.cancel_goal_async()</code></pre>
<p><strong>9. 결과 Future 완료 대기 → 상태와 결과 읽기</strong>
<code>status</code>는 성공, 취소, 중단 같은 상태고, <code>result</code>가 서버가 <code>return</code>한 데이터다. 서버 6-4번의 <code>succeed()</code>와 <code>return</code>이 여기서 각각 <code>status</code>와 <code>result</code>로 나온다.</p>
<pre><code class="language-python">rclpy.spin_until_future_complete(node, result_future)
response = result_future.result()
print(response.status, list(response.result.sequence))</code></pre>
<p><strong>10. 종료 처리</strong></p>
<pre><code class="language-python">node.destroy_node()
rclpy.shutdown()</code></pre>
<h2 id="6-goal-feedback-result는-어디서-만들어져서-어디로-가나">6. Goal, Feedback, Result는 어디서 만들어져서 어디로 가나</h2>
<p>블럭이 많아서 헷갈리는데, 결국 데이터 세 개가 오가는 거다.</p>
<table>
<thead>
<tr>
<th>데이터</th>
<th>만드는 쪽</th>
<th>보내는 방법</th>
<th>받는 쪽</th>
</tr>
</thead>
<tbody><tr>
<td>Goal</td>
<td>클라이언트 <code>Fibonacci.Goal()</code></td>
<td><code>send_goal_async(goal)</code></td>
<td>서버 <code>goal_callback(goal)</code>, <code>handle.request</code></td>
</tr>
<tr>
<td>Feedback</td>
<td>서버 <code>Fibonacci.Feedback()</code></td>
<td><code>handle.publish_feedback(fb)</code></td>
<td>클라이언트 <code>feedback_callback(msg)</code> → <code>msg.feedback</code></td>
</tr>
<tr>
<td>Result</td>
<td>서버 <code>Fibonacci.Result()</code></td>
<td><code>execute</code>에서 <code>return result</code></td>
<td>클라이언트 <code>get_result_async()</code> → <code>response.result</code></td>
</tr>
</tbody></table>
<h2 id="정리">정리</h2>
<ol>
<li>Service는 요청 한 번에 응답 한 번이고, Action은 Service 3개와 Topic 2개를 엮어서 오래 걸리는 일을 진행 상황 확인과 취소까지 하면서 처리한다.</li>
<li>빌드는 <code>.action</code> 작성 → CMake/package.xml 등록 → <code>colcon build</code> → import 순서이고, 서버는 <code>ActionServer</code> + 콜백 3개, 클라이언트는 <code>ActionClient</code> + Future가 기본적인 구성이다.</li>
<li>서버는 <code>succeed()</code>(상태)와 <code>return</code>(데이터)을 둘 다 해야 하고, 취소가 돌 수 있도록 멀티스레드 executor가 필요하다.</li>
<li>이거 전부 소켓 원리 ㅇㅇ</li>
</ol>