# FunctionalProgrammingPython
> open source book 번역 정리

### Class ShortCut

for쓸때 10줄이상 가독성 떨어진다.

Functions are first class(objects). That is, everything you can do with "data"="값"

꼬리재귀를 언어자체에서 제거해주지 않는다.

'함수는 한꺼번에 처리를 할 때 사용한다'-> 하나씩처리하는 기능에서 안좋다.

side effect issue 

cf) global variable

Python is most definitely not a "pure functional programming language"

Operator -> 연산자를 함수로 만들어서 사용.
- itertools
- functools
- operator : 모든 연산자를 함수로 바꾼다.

higher order function -> 인자를 함수로

함수를 사용하면 재사용 가능하다. 멀티프로세싱할때에도 사용할 수 있다.

> 오컴의 면도날

덕 타이핑

Recursion : 파이썬에서는 꼬리함수처리 지원을 해주지 않아서 따로 처리를 해줘야한다.

Eliminating Loop : for문*을 안쓴다.

## Index
0. Preface
1. (Avoiding) Flow Control
2. Callables
3. Lazy Evaluation
4. Higher-Order Functions

### Preface
**What Is Functional Programming?**
Personally, I would roughly characterize functional programming as having at least several of the following characteristics. Languages that get called functional make these things easy, and make other things either hard or impossible
* Functions are first class (objects). That is, everything you can do with "data" can be done with functions themselves (such as passing a function to another function).
* Recursion is used as a primary control structure. In some languages, no other "loop" construct exists.
* There is a focus on list processing (for example, it is the source of the name Lisp). Lists are often used with recursion on sublists as a substitute for loops.
* "Pure" functional languages eschew side effects. This excludes the almost ubiquitous pattern in imperative languages of assigning first one, then another value to the same variable to track the program state
> "Pure" functional languages eschew side effects. 순수성은 사이드 이팩트를 피한다. But 파이썬은 순수하지 않다.
* Functional programming either discourages or outright disallows statements, and instead works with the evaluation of expressions (in other word, functions plus arguments). In the pure case, one program is one expression (plus supporting definitions).
* Functional programming worries about what is to be computed rather than how it is to be computed.
* Much functional programming utilizes "higher order" functionas (in other words, functions that operate on functions that operate on functions).


