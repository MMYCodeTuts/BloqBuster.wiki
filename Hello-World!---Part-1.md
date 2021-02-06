## Hello World!- Part 1: Create HelloWorldController class

Code Locations:
* Branch: _hello-world-part-1_
* [Branch Link](https://github.com/MMYCodeTuts/BloqBuster/tree/hello-world-part-1)
* Project starter created from [Spring Initializr](https://start.spring.io/)

_Before starting, you should have either created a new project similar to the base **hello-world** branch or pulled the one from this repo._

<p>We want to learn how to create applications using kotlin and springboot, but there's a lot to do. In fact, there is so much to learn and to write that it can be overwhelming. If we try to take on everything at once we will quickly find ourselves stuck in analysis paralysis - roaming through tutorials, articles, and stackoverflow pages while the hours pass and we are no more confident in our ability to write spring applications than when we started. Yikes! How do we even begin?</p>
<p align="center">
  <img src="images/confused_homer.jpg" />
</p>
<p>
Let's start by taking a breath and thinking about the smallest bite we can take. The simplest thing we could do right now is to probably write a simple class with a simple method that returns a simple message we could return to a user: "Hello World!" later. But where is a good place to start? A test of course!
</p>
<p>Inside the <b>src/test/kotlin</b> directory and under the <b>com.mmycodetuts.BloqBuster</b> package create a new package call <b>helloWorld</b>, and then create a new kotlin class <b>HelloWorldControllerTest.kt</b>. Now, create a test method clearly stating what it is that we want our test to verify that our class does. Something like <em>when calling get hello world then hello world is returned</em> should suffice.</p>
<pre><code>
package com.mmycodetuts.BloqBuster.helloWorld

import org.junit.jupiter.api.Test

class HelloWorldControllerTest {

    @Test
    fun `when calling get hello world then hello world is returned`() {

    }

}
</code></pre>

