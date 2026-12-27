<blockquote>
<p><strong>Today I Learned</strong>
<strong>2026.12.24</strong></p>
<p>이번 글은 문제 상황이 생겼을 때 디버깅과 테스트 전략에 대해 적은 글이다.</p>
</blockquote>
<p>오늘은 문제 상황이 생겼을 때 디버깅과 테스트 전략에 대해 확인했던 것을 적어볼 것이다. 디버깅과 예외처리는 다른 소프트웨어에서 매우 중요하고 테스트 전략 또한 매우매우 중요하기 때문에 이것들을 중점적으로 파헤쳐볼 예정이다.</p>
<h2>1. 데이터가 안 오는데 어디부터 봐야 할까?</h2>
<p><img alt="image" src="https://velog.velcdn.com/images/indigochi1d/post/37dd6031-f847-4c23-ac23-7d0880effb98/image.png" />
위의 그림을 보면 노드끼리 통신할 때 생기는 문제가 세 가지로 나뉜다. 연결되기 전에 보낸 메시지가 사라지는 경우, 같은 채널을 써서 다른 메시지가 섞이는 경우, 통신 설정(QoS)이 달라서 메시지가 아예 안 오는 경우이다. 셋 다 코드의 계산은 맞는데 결과가 이상하게 보이기 때문에, 코드를 고치기 전에 어디서 끊겼는지부터 찾아야 한다.</p>
<p>먼저 데이터가 안 올 때 확인하는 순서이다. 있는지, 내용, 주기, 연결 순서로 좁혀 나간다.</p>
<pre><code class="language-bash">ros2 topic list                 # 1. 이름이 있나
ros2 topic echo /ch16/signal    # 2. 내용이 오나
ros2 topic hz   /ch16/signal    # 3. 주기가 맞나
ros2 topic info /ch16/signal    # 4. 보내는 노드가 있나
</code></pre>
<p>여기서 내가 틀렸던 부분은 <code>list</code>에 이름이 있으면 데이터도 오고 있다고 생각한 것이다. 받는 노드만 켜져 있어도 토픽 이름은 나온다. 그래서 <code>echo</code>가 비어 있다면 <code>info</code>에서 <code>Publisher count</code>가 0인지 확인해야 한다.</p>
<p>그럼 <code>echo</code>로는 값이 잘 나오는데 RViz2에서만 마커가 안 보이는 경우는 어떨까? 이때는 먼저 마커의 값 네 개를 본다.</p>
<ul>
<li><code>scale</code>이 0이면 크기가 없어서 안 보인다.</li>
<li><code>color.a</code>가 0이면 투명해서 안 보인다.</li>
<li><code>frame_id</code>가 TF에 없는 이름이면 어디에 그릴지 알 수 없다.</li>
<li><code>lifetime</code>이 너무 짧으면 깜빡인다. 반대로 0은 바로 사라진다는 뜻이 아니라 계속 남는다는 뜻이다.</li>
</ul>
<p>네 값이 모두 정상이라면 QoS를 의심한다. 보내는 쪽이 <code>BEST_EFFORT</code>이고 받는 쪽이 <code>RELIABLE</code>이면 둘은 연결되지 않는다. 양쪽의 설정은 <code>ros2 topic info -v</code>로 확인할 수 있다.</p>
<p>원인을 바로 찾기 어렵다면 상황을 녹화해 두고 다시 재생하면서 확인하면 된다.</p>
<pre><code class="language-bash">ros2 bag record -o bag_signal --topics /ch16/signal
ros2 bag info bag_signal
ros2 bag play bag_signal
</code></pre>
<p>초당 10번 보내는 토픽을 12초 동안 녹화하면 약 120건이 나와야 한다. 재생했을 때 앞의 몇 건만 빠졌다면 두 노드가 연결되기 전에 지나간 것이고, 한 건도 안 왔다면 토픽 이름이나 QoS가 다른 것이다. 이때 원인은 한 번에 하나씩만 바꿔 가며 찾아야 한다. 둘을 같이 바꾸면 무엇 때문에 해결됐는지 알 수 없기 때문이다.</p>
<p>다음은 예외 처리이다. 로봇에서 오류가 났을 때는 정지가 먼저이고, 로그는 그다음이다.</p>
<pre><code class="language-python">except ValueError as e:                    # 예상한 오류만 잡는다
    self.publish_cmd(0.0)                  # 1. 정지
    self.get_logger().error(f&quot;실패: {e}&quot;)  # 2. 기록
</code></pre>
<p>예상한 오류만 잡은 뒤 속도 0을 먼저 보내고, 그다음에 기록을 남기는 코드이다.</p>
<p>그럼 아래의 경우는 어떨까?</p>
<pre><code class="language-python">except ValueError:
    pass
</code></pre>
<p>노드는 죽지 않으니 괜찮아 보이지만 이렇게 넘기면 안 된다. 정지 명령도 기록도 남지 않아서 문제가 생겼다는 사실조차 알 수 없다. 그렇다고 예외를 아예 안 잡으면 노드가 죽는다. 그러면 멈추라고 말해 줄 노드가 없어져서 로봇이 마지막 속도로 계속 갈 수도 있다.</p>
<p>로그도 많이 남긴다고 좋은 것은 아니다. 같은 경고를 초당 10번씩 찍으면 1분에 600줄이 쌓여서 정작 중요한 로그가 묻힌다.</p>
<h2>2. 테스트를 통과하면 맞는 코드일까?</h2>
<p><img alt="image" src="https://velog.velcdn.com/images/indigochi1d/post/1d129a6f-d218-46cf-a4d6-4e662616f911/image.png" /></p>
<p>위의 그림을 보면 테스트는 단위, 통합, 시스템의 세 층으로 나뉜다. 장애물 앞에서 멈추는 로봇을 예로 들면, 거리를 보고 멈출지 판단하는 계산은 단위 테스트에서, 거리 메시지를 받아 정지 명령을 보내는지는 통합 테스트에서, 로봇이 정말 멈추는지는 시스템 테스트에서 확인한다. 위로 갈수록 느리고 원인을 찾기 어려워지기 때문에 아래층에서 확인할 수 있는 것은 아래층에서 확인하는 것이 좋다.</p>
<p>어느 층에 넣을지 헷갈린다면 &quot;노드를 켜지 않고도 확인할 수 있나?&quot;를 먼저 물어보면 된다. 그렇다면 단위 테스트이다. 그러려면 계산을 ROS와 떼어 놓아야 한다.</p>
<pre><code class="language-python">def compute_stop_distance(v, decel):
    if not (math.isfinite(v) and math.isfinite(decel)):
        raise ValueError(&quot;v and decel must be finite&quot;)
    if v &lt; 0:
        raise ValueError(&quot;v is a speed magnitude and must be &gt;= 0&quot;)
    if decel &lt;= 0:
        raise ValueError(&quot;decel is a deceleration magnitude and must be &gt; 0&quot;)
    return v * v / (2.0 * decel)
</code></pre>
<p>속도와 감속도로 정지 거리를 구하는 함수이다. <code>rclpy</code>를 전혀 쓰지 않기 때문에 노드를 켜지 않고 숫자만 넣어서 바로 검사할 수 있다.</p>
<p>그럼 아래의 테스트는 어떨까?</p>
<pre><code class="language-python">def test_v1(self):
    self.assertAlmostEqual(compute_stop_distance(1.0, 2.0), 0.25)
</code></pre>
<p>통과는 하지만 약한 테스트이다. 1은 제곱해도 1이라서, 제곱을 빼먹은 <code>v / (2.0 * decel)</code>이라는 틀린 공식도 똑같이 0.25가 나온다. 그래서 틀린 답이 드러나는 값을 넣어야 한다.</p>
<pre><code class="language-python">def test_v2_decel2(self):
    self.assertAlmostEqual(compute_stop_distance(2.0, 2.0), 1.0)

def test_negative_speed_is_error(self):
    with self.assertRaises(ValueError):
        compute_stop_distance(-1.0, 2.0)
</code></pre>
<p>속도에 2를 넣으면 맞는 공식은 1.0, 틀린 공식은 0.5가 나와서 바로 걸러진다. 두 번째 테스트처럼 음수 속도 같은 잘못된 입력에 오류가 제대로 나는지도 확인해야 한다.</p>
<p>계산이 맞아도 메시지가 안 오면 소용이 없다. 이 부분은 통합 테스트에서 확인한다.</p>
<pre><code class="language-python">@pytest.mark.launch_test
def generate_test_description():
    return LaunchDescription([
        Node(package=&quot;ch16_basic&quot;, executable=&quot;signal_publisher&quot;,
             namespace=&quot;ch16&quot;, output=&quot;screen&quot;),
        Node(package=&quot;ch16_basic&quot;, executable=&quot;listener&quot;,
             namespace=&quot;ch16&quot;, output=&quot;screen&quot;),
        launch_testing.actions.ReadyToTest(),
    ])


class TestSignalFlow(unittest.TestCase):
    def test_listener_receives(self, proc_output):
        proc_output.assertWaitFor(&quot;RECEIVED&quot;, timeout=30)
</code></pre>
<p>보내는 노드와 받는 노드를 실제로 켜고, 받는 쪽에서 <code>RECEIVED</code>가 출력되는지 최대 30초까지 기다리는 테스트이다. 여기서 중요한 것은 정해진 시간만큼 무조건 쉬는 것이 아니라 조건이 만족될 때까지 기다린다는 점이다. 노드는 켜자마자 연결되지 않기 때문에, 고정된 시간만 기다리면 코드가 맞아도 가끔 실패할 수 있다.</p>
<p>같은 이유로 메시지를 한 번만 보내는 테스트라면 연결된 것을 확인한 뒤에 보내야 한다. 여러 테스트를 동시에 돌릴 때는 <code>ROS_DOMAIN_ID</code>를 나눠서 서로의 메시지가 섞이지 않게 한다. 1번에서 본 통신 문제가 테스트에서도 그대로 나타나는 것이다.</p>
<p>마지막으로 이런 테스트는 CI에 연결해 두면 코드를 올릴 때마다 자동으로 돌아간다.</p>
<h2>정리</h2>
<ol>
<li>데이터가 안 오면 있는지, 내용, 주기, 연결 순서로 좁히고, 원인은 한 번에 하나씩 바꿔서 찾는다.</li>
<li>오류가 나면 정지가 먼저이고 로그는 그다음이다. <code>pass</code>로 넘기지 않는다.</li>
<li>계산은 단위, 메시지 전달은 통합, 전체 동작은 시스템 테스트에서 확인하고, 틀린 답이 드러나는 값을 넣는다.</li>
</ol>