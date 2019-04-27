#### [Mockito library](https://site.mockito.org/) <sup>[See release notes page](https://github.com/mockito/mockito/blob/release/2.x/doc/release-notes/official.md), javadoc [2.6.8](https://static.javadoc.io/org.mockito/mockito-core/2.6.8/org/mockito/Mockito.html), [2.27.0](https://static.javadoc.io/org.mockito/mockito-core/2.27.0/org/mockito/Mockito.html) </sup>

<img src="https://static.javadoc.io/org.mockito/mockito-core/2.6.8/org/mockito/logo.png" height="77px" alt="Mockito logo"> Most popular Mocking framework for unit tests written in Java

> Search / Ask question on [stackoverflow](https://stackoverflow.com/questions/tagged/mockito)

The Mockito library enables mock creation, verification and stubbing.

Main reference documentation features:

 * [mock()](https://static.javadoc.io/org.mockito/mockito-core/2.27.0/org/mockito/Mockito.html#mock-java.lang.Class-)/[@Mock](http://javadoc.io/page/org.mockito/mockito-core/latest/org/mockito/Mock.html): create mock
    * optionally specify how it should behave via [Answer](http://javadoc.io/page/org.mockito/mockito-core/latest/org/mockito/stubbing/Answer.html)/[MockSettings](http://javadoc.io/page/org.mockito/mockito-core/latest/org/mockito/MockSettings.html)
    * [when()](http://javadoc.io/page/org.mockito/mockito-core/latest/org/mockito/Mockito.html#when-T-)/[given()](http://javadoc.io/page/org.mockito/mockito-core/latest/org/mockito/BDDMockito.html#given-T-) to specify how a mock should behave
    * If the provided answers don’t fit your needs, write one yourself extending the Answer interface
 * [spy()](http://javadoc.io/page/org.mockito/mockito-core/latest/org/mockito/Mockito.html#spy-T-)/[@Spy](http://javadoc.io/page/org.mockito/mockito-core/latest/org/mockito/Spy.html): partial mocking, real methods are invoked but still can be verified and stubbed
 * [@InjectMocks](https://static.javadoc.io/org.mockito/mockito-core/2.27.0/org/mockito/InjectMocks.html): automatically inject mocks/spies fields annotated with @Spy or @Mock
 * [verify()](https://static.javadoc.io/org.mockito/mockito-core/2.27.0/org/mockito/Mockito.html#verify-T-): to check methods were called with given arguments
    * can use flexible argument matching, for example any expression via the [any()](http://javadoc.io/page/org.mockito/mockito-core/latest/org/mockito/ArgumentMatchers.html#any--)
    * or capture what arguments were called using [@Captor](http://javadoc.io/page/org.mockito/mockito-core/latest/org/mockito/Captor.html) instead
 * Try Behavior-Driven development syntax with [BDDMockito](http://javadoc.io/page/org.mockito/mockito-core/latest/org/mockito/BDDMockito.html)
 * Use Mockito on Android, thanks to the team working on [dexmaker](https://github.com/crittercism/dexmaker)

---

discoversdk.com

 * [Getting Started with Mockito](http://www.discoversdk.com/blog/getting-started-with-mockito)
 * [Mockito - Creating Spies](http://www.discoversdk.com/blog/mockito-creating-spies)

[DZONE](https://dzone.com/articles/love-spring-testing-even-more-with-mocking-and-uni) « A mocked service replaces multiple dependencies

![](https://blog.parasoft.com/hs-fs/hubfs/Blogs/Screen%20Shot%202017-12-18%20at%2010.16.23%20AM.png?t=1513789079060&width=704&height=252&name=Screen%20Shot%202017-12-18%20at%2010.16.23%20AM.png)
