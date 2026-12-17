<blockquote>
<p><strong>Today I Learned</strong>
<strong>2025.12.14</strong></p>
<p>이번 글은 C++로 메모리 관리를 하는 방법을 배우면서 느낀 것들에 대해 적은 글이다.</p>
</blockquote>
<p>오늘은 C++로 메모리 관리를 할 때 어떤 것들이 가능하고 문법은 어떻게 되는지에 대해 공부했던 것을 적어볼 것이다. 사실 Chromium기여를 통해 c++에 대해서 약간 알고 있긴 했지만 이번에 제대로 c++이 메모리를 어떻게 관리하고 어떻게 구현하고 있는지에 대해 알아볼 수 있어서 많이많이많이많이 재밌었다.</p>
<h2 id="1-하드웨어와-메모리">1. 하드웨어와 메모리</h2>
<p><img alt="" src="https://velog.velcdn.com/images/indigochi1d/post/b098a572-d7b6-4b9a-8a03-1e4ca4650973/image.png" />
위의 그림을 보면 일단 컴퓨터를 구성하는 가장 기본적인 골자들로만 구성해보았다.  그림의 숫자와 같이 사용자가 운영체제의 커널을 통해 어떤 일을 시키면 운영체제는 SSD나 HDD같은 보조기억장치로부터 데이터를 꺼내서 RAM에 넣고 CPU로 하여금 그것들을 연산시킨다. 물론 CPU내의 ALU가 한다. 이 때 <del>하이닉스의(사주세요)</del> 메모리(RAM)의 내부를 까보면 총 네가지 영역으로 나뉘는데 코드 영역, 데이터 영역, 힙 영역, 스택 영역 이렇게 나뉜다. 
b의 그림을 보면 그게 잘 나와있는데 이 때 힙 영역과 스택 영역에 첨언이 달려있다. 힙 영역은 런타임에 크기를 결정하고 스택 영역은 컴파일 타임에 크기를 결정한다. 어느 프로그래밍 언어에서나 거의 같은 구조를 가지고 있기에 알고 있는 내용이었지만 C++에서는 어떤지 정리해나가며 아래의 글을 적어내려 볼 것이다.</p>
<h2 id="2-힙-영역과-스택-영역">2. 힙 영역과 스택 영역</h2>
<p>먼저 스택 영역이다.</p>
<pre><code class="language-cpp">void func(int x) {          // 매개변수 x → 스택
    int a = 10;             // 지역 변수 → 스택
    double arr[3] = {1, 2, 3}; // 지역 배열 → 스택
    std::string s = &quot;hi&quot;;   // 객체 s 자체 → 스택
}                           // } 에서 전부 자동 해제</code></pre>
<p>스택 영역의 것들은 보통 스코프가 사라지면 따라서 전부 사라진다. 메모리에서 없어진다는 뜻이다. 스택 변수는 함수가 끝날 때 컴파일러가 미리 넣어 둔 코드가 스택 포인터를 되돌리고 소멸자를 호출해서 사라진다. 따라서 그림 b에 있던 컴파일 타임에 크기가 결정될 수 있는 것이다. 보통 우리가 쉽게 생각하는 일반적으로 선언된 변수, 배열 등이 있다.</p>
<p>이제 힙 영역이다.</p>
<pre><code class="language-cpp">void func() {
    int* p = new int(10);           // int 10 → 힙
    int* arr = new int[100];        // 배열 100칸 → 힙

    auto u = std::make_unique&lt;int&gt;(20);  // int 20 → 힙 (자동 해제)
    std::vector&lt;int&gt; v(1000);       // 원소 1000개 → 힙

    delete p;
    delete[] arr;
}</code></pre>
<p>힙 영역에서는 직접 해제하거나 스마트 포인터가 해제한다. 그럼 아래의 경우는 어떨까?</p>
<pre><code class="language-cpp">#include &lt;iostream&gt;

struct Item {
    Item()  { std::cout &lt;&lt; &quot;Item 생성\n&quot;; }
    ~Item() { std::cout &lt;&lt; &quot;Item 소멸\n&quot;; }
};

struct Player {
    Item* p;                                       // 힙의 Item을 가리킬 포인터
    ~Player() { std::cout &lt;&lt; &quot;Player(a) 소멸\n&quot;; } // p를 delete하지 않음
};

int main() {
    Player a;                 // 스택 
    a.p = new Item();         // 힙

    std::cout &lt;&lt; &quot;a.p = &quot; &lt;&lt; a.p &lt;&lt; &quot;\n&quot;;

}  </code></pre>
<p><code>main</code>함수가 끝나면 Player 포인터 변수인 <code>p</code>는  메모리에서 해제될까? 답은 아니다. 만약 이대로 쓴다면 <code>Item</code>은 힙 영역에서 가리키는 포인터가 없기 때문에 메모리 누수가 생긴다. </p>
<p><img alt="" src="https://velog.velcdn.com/images/indigochi1d/post/bd5e716a-5c64-4f9d-8049-fc8b604cfedb/image.png" /></p>
<pre><code class="language-cpp"> delete a.p</code></pre>
<p>따라서 위와 같이 직접 <code>delete</code> 해주어야 힙에서 메모리 누수가 생기지 않는다. Java나 TS같은 경우 GC가 있지만 c++에는 GC가 없기 때문에 이런 것들을 잘 챙겨주어야한다.</p>
<h2 id="3-근데-클로드가-10000줄을-만들어버렸어-당신-메모리-누수된-포인터-눈으로-다-볼래">3. 근데 클로드가 10000줄을 만들어버렸어. 당신 메모리 누수된 포인터 눈으로 다 볼래?</h2>
<p>라고 물어본다면 나는 못 본다. 그럼 이걸 관리는 해야하지만 하나하나 챙길 수 없는데 이 때 등장한 개념이 <a href="https://wikidocs.net/300298">스마트포인터</a>다. 
스마트 포인터의 아이디어는 생각보다 단순하다. 2장에서 스택에 있는 객체는 스코프가 끝나면 소멸자가 자동으로 불린다고 했는데, 그럼 힙을 가리키는 포인터를 스택 객체 하나로 감싸고, 그 객체의 소멸자에서 <code>delete</code>를 대신 해주면 되는 거다. 이렇게 자원의 수명을 객체의 수명에 묶어버리는 방식을 <span style="background-color: #fff3bf; color: #212529;"><strong>RAII</span></strong>라고 부른다. 이름은 거창한데 결국 &quot;치우는 건 소멸자한테 맡기자&quot;는 얘기다.</p>
<p>가장 기본은 <code>unique_ptr</code>다. 이름 그대로 주인이 딱 한 명이라서 복사는 안 되고 <code>std::move</code>로 소유권을 넘기는 것만 된다.</p>
<pre><code class="language-cpp">struct Player {
    std::unique_ptr&lt;Item&gt; p;
    ~Player() { std::cout &lt;&lt; &quot;Player(a) 소멸\n&quot;; }
};

int main() {
    Player a;
    a.p = std::make_unique&lt;Item&gt;();
}   // Item 생성 → Player(a) 소멸 → Item 소멸</code></pre>
<p>아까 누수가 났던 코드랑 거의 똑같은데 <code>delete</code>를 한 줄도 안 썼는데도 Item이 잘 소멸된다. 근데 주인이 한 명이면 안 되는 상황도 있다. 여러 곳에서 같은 객체를 같이 쓰고 싶을 때다.</p>
<h2 id="4-shared_ptr-다-같이-쓰고-마지막-사람이-불-끄기">4. shared_ptr: 다 같이 쓰고 마지막 사람이 불 끄기</h2>
<p><code>shared_ptr</code>는 주인이 여러 명일 수 있는 스마트 포인터다. 대신 지금 몇 명이 이 객체를 들고 있는지 세는 숫자(참조 카운트)를 같이 들고 다닌다. 복사될 때마다 1씩 늘고, <code>shared_ptr</code>가 하나 사라질 때마다 1씩 줄고, 0이 되는 순간 객체를 <code>delete</code>한다. 마지막에 나가는 사람이 불 끄고 나가는 거다.</p>
<pre><code class="language-cpp">int main() {
    auto sword = std::make_shared&lt;Item&gt;();
    std::cout &lt;&lt; sword.use_count() &lt;&lt; &quot;\n&quot;;      // 1

    {
        auto another = sword;                    // 복사 → 같은 Item을 가리킴
        std::cout &lt;&lt; sword.use_count() &lt;&lt; &quot;\n&quot;;  // 2
    }                                            // another 소멸

    std::cout &lt;&lt; sword.use_count() &lt;&lt; &quot;\n&quot;;      // 1
}   // sword 소멸 → 0 → Item 소멸</code></pre>
<p>여기까지만 보면 그냥 GC 비슷한 거 아닌가 싶은데(?) 카운트로만 판단하다 보니 생기는 구멍이 하나 있다.</p>
<h2 id="5-순환-참조와-weak_ptr">5. 순환 참조와 weak_ptr</h2>
<p>근데 이 때 두 객체가 서로를 <code>shared_ptr</code>로 가리키면 어떻게 될까?</p>
<pre><code class="language-cpp">struct Node {
    std::shared_ptr&lt;Node&gt; next;
    ~Node() { std::cout &lt;&lt; &quot;Node 소멸\n&quot;; }
};

int main() {
    auto a = std::make_shared&lt;Node&gt;();
    auto b = std::make_shared&lt;Node&gt;();
    a-&gt;next = b;   // b의 카운트 2
    b-&gt;next = a;   // a의 카운트 2
}   // a, b 지역 변수 소멸 → 각각 1 → 끝</code></pre>
<p><code>main</code>이 끝나면 지역 변수 <code>a</code>, <code>b</code>가 사라지면서 카운트가 하나씩 줄긴 하는데, 서로가 서로를 붙잡고 있어서 1에서 더 안 내려간다. 결국 <span style="color: #fa5252;"><strong>Node 소멸</strong></span>은 한 번도 안 찍히고 둘 다 힙에 그대로 남는다. 스마트 포인터를 썼는데도 누수가 나는 거다. 서로 <strong><span style="color: #fa5252;">&quot;너 먼저 나가&quot;</span></strong> 하고 있는 상황이다.</p>
<p>이걸 끊어주는 게 <code>weak_ptr</code>다. <code>weak_ptr</code>는 객체를 가리키긴 하지만 카운트는 올리지 않는다. 그래서 한쪽 방향만 <code>weak_ptr</code>로 바꾸면 순환이 끊긴다.</p>
<pre><code class="language-cpp">struct Node {
    std::shared_ptr&lt;Node&gt; next;
    std::weak_ptr&lt;Node&gt; prev;   // 뒤를 가리키는 건 weak로
    ~Node() { std::cout &lt;&lt; &quot;Node 소멸\n&quot;; }
};</code></pre>
<p>대신 <code>weak_ptr</code>는 카운트를 안 올리기 때문에 가리키는 객체가 이미 사라졌을 수도 있다. 그래서 바로 <code>-&gt;</code>로 못 쓰고 <code>lock()</code>으로 <code>shared_ptr</code>를 잠깐 받아와서 살아있는지 확인하고 써야 한다.</p>
<pre><code class="language-cpp">std::weak_ptr&lt;Item&gt; w;
{
    auto s = std::make_shared&lt;Item&gt;();
    w = s;
    if (auto p = w.lock()) {
        std::cout &lt;&lt; &quot;아직 살아있음\n&quot;;
    }
}   // s 소멸 → Item 소멸

if (w.expired()) {
    std::cout &lt;&lt; &quot;이미 없음\n&quot;;
}</code></pre>
<p>정리하면 소유하는 쪽은 <code>shared_ptr</code>, 그냥 보기만 하는 쪽은 <code>weak_ptr</code>로 두는 거다. 부모가 자식을 <code>shared_ptr</code>로 들고, 자식은 부모를 <code>weak_ptr</code>로 가리키는 식으로 쓰면 된다.</p>
<h2 id="정리">정리</h2>
<ol>
<li>C++에는 GC가 없어서 스택은 스코프가 끝날 때 자동으로 정리되지만 힙은 직접 <code>delete</code>하거나 스마트 포인터에 맡겨야 한다.</li>
<li><code>unique_ptr</code>는 주인이 한 명, <code>shared_ptr</code>는 참조 카운트로 여러 명이 같이 들고 있다가 0이 되면 해제된다.</li>
<li><code>shared_ptr</code>끼리 서로 가리키면 카운트가 0이 안 돼서 누수가 나고, 한쪽을 카운트를 안 올리는 <code>weak_ptr</code>로 바꿔서 순환을 끊는다.</li>
</ol>