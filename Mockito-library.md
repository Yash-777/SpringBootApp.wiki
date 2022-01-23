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

----

<details>
  <summary>Click to expand! - Student,Course</summary>
  
```java
public class Student {
  private String id;
  private String name;
  private String description;
  private List<Course> courses;
}
public class Course {
  private String id;
  private String name;
  private String description;
  private List<String> steps;
}
```
</details>


<details>
  <summary>Click to expand! - StudentController</summary>
  
```java
@RestController
public class StudentController {

  @Autowired
  private StudentService studentService;
  
  @GetMapping("/students/{studentId}/courses/{courseId}")
  public Course retrieveDetailsForCourse(@PathVariable String studentId, @PathVariable String courseId) {
    return studentService.retrieveCourse(studentId, courseId);
  }
  
  @PostMapping("/students/{studentId}/courses")
  public ResponseEntity<Void> registerStudentForCourse(@PathVariable String studentId, @RequestBody Course newCourse) {

    Course course = studentService.addCourse(studentId, newCourse);

    if (course == null) return ResponseEntity.noContent().build();

    URI location = ServletUriComponentsBuilder.fromCurrentRequest().path("/{id}").buildAndExpand(course.getId()).toUri();

    return ResponseEntity.created(location).build();
  }
}
```
</details>

Add spring-security-test for disabling security in unit tests
```xml
<dependency>
    <groupId>org.springframework.security</groupId>
    <artifactId>spring-security-test</artifactId>
    <scope>test</scope>
</dependency>
```

<details open>
  <summary>Click to close! - StudentControllerTest</summary>
  
```java
@RunWith(SpringRunner.class)
@WebMvcTest(value = StudentController.class)
@WithMockUser
public class StudentControllerTest {

  @Autowired
  private MockMvc mockMvc;

  @MockBean
  private StudentService studentService;

  Course mockCourse = new Course("Course1", "Spring", "10Steps",
      Arrays.asList("Learn Maven", "Import Project", "First Example", "Second Example"));

  String exampleCourseJson = "{\"name\":\"Spring\",\"description\":\"10Steps\",\"steps\":[\"Learn Maven\",\"Import Project\",\"First Example\",\"Second Example\"]}";

  @Test
  public void retrieveDetailsForCourse() throws Exception {

    Mockito.when( studentService.retrieveCourse(Mockito.anyString(), Mockito.anyString()) )
        .thenReturn(mockCourse);

    RequestBuilder requestBuilder = MockMvcRequestBuilders.get("/students/Student1/courses/Course1").accept(MediaType.APPLICATION_JSON);

    MvcResult result = mockMvc.perform(requestBuilder).andReturn();

    System.out.println(result.getResponse());
    String expected = "{id:Course1,name:Spring,description:10Steps}";

    // {"id":"Course1","name":"Spring","description":"10 Steps, 25 Examples and 10K Students","steps":["Learn Maven","Import Project","First Example","Second Example"]}

    JSONAssert.assertEquals(expected, result.getResponse().getContentAsString(), false);
  }

  @Test
  public void createStudentCourse() throws Exception {
    Course mockCourse = new Course("1", "Smallest Number", "1",
                 Arrays.asList("1", "2", "3", "4"));

    // studentService.addCourse to respond back with mockCourse
    Mockito.when(
        studentService.addCourse(Mockito.anyString(),
            Mockito.any(Course.class))).thenReturn(mockCourse);

    // Send course as body to /students/Student1/courses
    RequestBuilder requestBuilder = MockMvcRequestBuilders
        .post("/students/Student1/courses")
        .accept(MediaType.APPLICATION_JSON).content(exampleCourseJson)
        .contentType(MediaType.APPLICATION_JSON);

    MvcResult result = mockMvc.perform(requestBuilder).andReturn();

    MockHttpServletResponse response = result.getResponse();

    assertEquals(HttpStatus.CREATED.value(), response.getStatus());

    assertEquals("http://localhost/students/Student1/courses/1", response.getHeader(HttpHeaders.LOCATION));
  }
}
```
</details>

#### [Unit Testing Rest Services with Spring Boot and JUnit](https://www.springboottutorial.com/unit-testing-for-spring-boot-rest-services)<sup>[Youtube](https://www.youtube.com/watch?v=RbZvXCAtMus&list=RDCMUCLz7LG4YVi7_iyk4yOARcxA&index=27)</sup>

 * **`@RunWith(SpringRunner.class)`** : SpringRunner is short hand for SpringJUnit4ClassRunner which extends BlockJUnit4ClassRunner providing the functionality to launch a Spring TestContext Framework.
 * **`@WebMvcTest(value = StudentController.class)`**: WebMvcTest annotation is used for unit testing Spring MVC application. This can be used when a test focuses only Spring MVC components. In this test, we want to launch only StudentController. All other controllers and mappings will not be launched when this unit test is executed.
 * **`@Autowired private MockMvc mockMvc`**: MockMvc is the main entry point for server-side Spring MVC test support. It allows us to execute requests against the test context.
 * **`@MockBean private StudentService studentService`**: MockBean is used to add mocks to a Spring ApplicationContext. A mock of studentService is created and auto-wired into the StudentController.
 * **`Mockito.when(studentService.retrieveCourse(Mockito.anyString(),Mockito.anyString())).thenReturn(mockCourse)`**: Mocking the method retrieveCourse to return the specific mockCourse when invoked. `Mockito.anyInt()`
 * **`MockMvcRequestBuilders.get("/students/Student1/courses/Course1").accept(MediaType.APPLICATION_JSON)`**: Creating a Request builder to be able to execute a get request to uri “/students/Student1/courses/Course1” with accept header as “application/json”
 * **`mockMvc.perform(requestBuilder).andReturn()`**: mockMvc is used to perform the request and return the response back.
 * **`JSONAssert.assertEquals(expected, result.getResponse().getContentAsString(), false)`**: We are using org.skyscreamer.jsonassert.JSONAssert. This allows us to do partial asserts against a JSON String. We are passing strict as false since we do not want to check for all fields in the response.

#### Mockito Annotations

 * @Mock
 * @InjectMocks
 * @RunWith(MockitoJUnitRunner.class)
 * @Captor

```java
@RunWith(MockitoJUnitRunner.class)
public class ListTest {

  //TodoService serviceMock = org.mockito.Mockito.mock( TodoService.class );
  @org.mockito.Mock
  TodoService serviceMock;
  
  //TodoBusinessService businessMock = new TodoBusinessService(serviceMock);
  @org.mockito.InjectMocks
  TodoBusinessService businessMock;
  
  //ArgumentCaptor<String> argumentCaptor = ArgumentCaptor.forClass(String.class);
  @org.mockito.Captor
  ArgumentCaptor<String> stringArgumentCaptor;
    
    @Test
    public void captureArgument() {
        ArgumentCaptor<String> argumentCaptor = ArgumentCaptor.forClass(String.class);
        List<String> allTodos = Arrays.asList("Learn Spring MVC", "Learn Spring", "Learn to Dance");
        assertEquals("Learn to Dance", argumentCaptor.getValue());
    }
}
```
