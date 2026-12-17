<blockquote>
<p><strong>Today I Learned</strong>
<strong>2025.12.10</strong></p>
<p>이번 글은 TypeScript로 익혀 둔 객체지향을 Python으로 옮기면서 경험했던 것들에 대해 적은 글이다.</p>
</blockquote>
<p>오늘은 클래스와 객체지향을 다시 익혔다. 사실 클래스, 상속, 다형성, 캡슐화 같은 개념은 TypeScript로 공부하면서 꽤 많이 써 봐서 개념 자체는 대부분 아는 거였다. 그래서 오늘은 개념을 새로 배웠다기보다는, 알고 있던 걸 Python 문법으로 포팅하는 연습에 가까웠다. 이번 글도 개념 설명보다는 <span style="background-color: #fff3bf; color: #212529;">&quot;TS에서는 이렇게 썼는데 Python에서는 이렇게 쓰더라&quot;</span> 위주로 정리해 보려고 한다.</p>
<h2 id="1-생성자-constructor는-__init__-this는-self">1. 생성자 constructor는 <code>__init__</code>, this는 self</h2>
<p>가장 먼저 눈에 들어온 건 생성자랑 this였다.</p>
<pre><code class="language-typescript">//typscript
class Counter { 
  count: number;
  constructor() { this.count = 0; }
  increase(): void { this.count += 1; }
}</code></pre>
<pre><code class="language-python"># python
class Counter:  
    def __init__(self):
        self.count = 0

    def increase(self) -&gt; None:
        self.count += 1</code></pre>
<p>TS에서는 필드를 클래스 위에 선언해 두고 constructor에서 값을 넣는데, Python은 따로 선언하는 곳 없이 <code>__init__</code> 안에서 <code>self.count = 0</code>으로 넣는 순간 속성이 생긴다.</p>
<p>그리고 self를 메서드마다 첫 번째 매개변수로 직접 적어 줘야 한다. 처음엔 귀찮다고 생각했는데, 알고 보니 <code>a.increase()</code>는 사실상 <code>Counter.increase(a)</code>를 호출하는 거고, 그래서 정의할 때는 self를 적고 호출할 때는 안 넣는 거였다. TS의 this처럼 암묵적으로 정해지는 게 아니라 그냥 평범한 매개변수다. 오히려 좋은 점도 있었다. TS에서는 <code>const f = a.increase; f()</code>처럼 메서드를 떼어 내면 this가 날아가서 bind를 해 줘야 했는데, Python은 <code>a.increase</code>를 꺼낼 때 이미 a가 묶여 있어서 그냥 호출해도 된다.</p>
<p>비교도 살짝 다르다. TS에서 객체끼리 <code>===</code>는 같은 객체인지를 보는데, Python에서는 그 역할을 <code>is</code>가 하고 <code>==</code>는 값이 같은지를 본다. 같은 클래스로 만든 카운터 두 개가 둘 다 0이어도 <code>a is b</code>는 False다.</p>
<h2 id="2-상속과-추상-메서드">2. 상속과 추상 메서드</h2>
<p>상속은 문법만 다르고 거의 그대로다. <code>class Lidar extends Sensor</code>가 <code>class Lidar(Sensor):</code>가 되고, <code>super(name, port)</code>가 <code>super().__init__(name, port)</code>가 된다.</p>
<p>달랐던 건 추상 메서드였다. TS에서는 <code>abstract read()</code>를 선언해 두면 자식이 구현 안 했을 때 컴파일 단계에서 막아 준다.</p>
<pre><code class="language-python">class Sensor:
    def read(self):
        raise NotImplementedError</code></pre>
<p>이건 호출했을 때 에러를 던질 뿐이라서, read()를 구현 안 한 자식 객체도 일단 만들어지긴 한다. 실행해 보기 전까지는 모른다는 거다. (Python에도 <code>abc</code> 모듈로 진짜 추상 클래스를 만드는 방법이 있긴 하다.)</p>
<p>타입도 비슷한 느낌이었다. <code>name: str</code>, <code>-&gt; None</code>처럼 쓰는 타입 힌트는 TS 타입이랑 생긴 건 거의 같은데, Python은 이걸 실행할 때 검사하지 않는다. <code>name</code>에 숫자를 넣어도 그냥 돈다. tsc처럼 막아 주는 게 아니라 사람과 에디터를 위한 표시에 가깝다.</p>
<p>다형성은 TS보다 오히려 더 느슨했다. Lidar, Imu, Ultrasonic을 한 리스트에 넣고 <code>for s in sensors: s.read()</code>로 돌리면 되는데, Python은 그 객체에 read()만 있으면 부모가 뭐든 상관하지 않는다. TS의 구조적 타이핑이랑 비슷한데, 그 검사마저 실행할 때 한다고 보면 된다.</p>
<h2 id="3-private이-없다">3. private이 없다</h2>
<p>TS에서는 <code>private</code>나 <code>#</code>을 붙이면 밖에서 접근을 막을 수 있었는데, Python에는 그런 키워드가 없다. 대신 이름 앞에 밑줄을 붙여서 <code>_values</code>라고 쓰면 <strong>&quot;이건 내부용이니까 건드리지 마&quot;</strong> 라는 약속이 된다. 말 그대로 약속이라서 밖에서 접근하면 그냥 된다. 밑줄 두 개(<code>__count</code>)는 이름을 바꿔서 상속할 때 이름이 겹치는 걸 줄여 주는 기능인데, 이것도 완전히 막아 주는 건 아니라고 한다.</p>
<p><code>getter</code>는 <code>@property</code>로 쓴다. TS의 <code>get mean(): number { ... }</code>가 Python에서는 이렇게 된다.</p>
<pre><code class="language-python">@property
def mean(self) -&gt; float:
    return sum(self._values) / len(self._values) if self._values else 0.0</code></pre>
<p>이러면 <code>buffer.mean()</code>이 아니라 <code>buffer.mean</code>처럼 속성처럼 꺼내 쓸 수 있다. 센서 값을 최대 N개까지만 저장하는 SensorBuffer를 만들 때, 값은 <code>push()</code>로만 넣고 평균은 <code>mean</code>으로만 읽게 만들어서 내부 리스트는 밖에서 안 건드리게 했다.</p>
<h2 id="4-ts에는-없던-것-매직-메서드">4. TS에는 없던 것: 매직 메서드</h2>
<p>이건 TS에서는 못 해 본 거라 제일 새로웠다. Python은 <code>__add__</code>, <code>__abs__</code>, <code>__repr__</code> 같은 특별한 이름의 메서드를 정의하면 연산자 동작을 바꿀 수 있다.</p>
<pre><code class="language-python">class Vector2:
    def __init__(self, x, y):
        self.x, self.y = x, y

    def __add__(self, other):
        return Vector2(self.x + other.x, self.y + other.y)

    def __abs__(self):
        return (self.x ** 2 + self.y ** 2) ** 0.5

    def __repr__(self):
        return f&quot;Vector2({self.x}, {self.y})&quot;</code></pre>
<p>이렇게 해 두면 <code>a + b</code>로 벡터를 더하고, <code>abs(v)</code>로 크기를 구하고, print하면 <code>Vector2(3, 4)</code>처럼 읽기 좋게 나온다. TS였으면 <code>a.add(b)</code>, <code>v.length()</code>처럼 메서드로 만들었을 텐데, 좌표 계산이 많은 로봇 코드에서는 수식처럼 쓸 수 있는 게 꽤 편할 것 같다. <code>__init__</code>도 사실 이 매직 메서드 중 하나였다.</p>
<h2 id="정리">정리</h2>
<ol>
<li>객체지향 개념은 언어가 달라도 같고, Python에서는 <code>__init__</code>, 명시적인 self, <code>super().__init__()</code>처럼 문법만 바뀐다.</li>
<li>TS가 컴파일 단계에서 막아 주던 것들(타입, private, abstract)을 Python은 관례와 실행 시점에 맡긴다.</li>
<li>대신 매직 메서드로 연산자 동작을 직접 정의할 수 있어서, 벡터 같은 수학 객체를 수식처럼 쓸 수 있다.</li>
</ol>