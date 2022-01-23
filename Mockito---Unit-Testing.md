[Mocking Framework](https://site.mockito.org/) for unit tests in Java <img alt="Mockito" src="https://github.com/mockito/mockito.github.io/raw/master/img/logo%402x.png" width="100">

#### Unit Testing with Mockito using MockitoRunner

Mockito Annotations - `@Mock`, `@InjectMocks`, `@RunWith(MockitoJUnitRunner.class)`

 * Use Annotation @Mock - Common Mock Obj for entire Class.
 * Using mock() method - specific to Test Function.

```java
@Mock DataRepository dataRepositoryMock // Create a mock for DataRepository.

DataRepository dataRepositoryMock = mock(DataRepository.class); //  We are using the mock method to create a mock.
```

`when()/given()` to specify how a mock should behave

```java
when(dataRepositoryMock.retrieveAllData()).thenReturn(new int[] { 24, 15, 3 }) // stubbing the mock to return specific data
```

```java
@InjectMocks BusinessService businessImpl // Inject the mocks as dependencies into BusinessService

BusinessService businessImpl = new BusinessService(dataRepositoryMock);
```

`@RunWith(MockitoJUnitRunner.class) public class BusinessServicesMockTest` - The JUnit Runner which causes all the initialization magic with @Mock and @InjectMocks to happen before the tests are run.

```java
import static org.mockito.Mockito.*;

// mock creation
List one_mockedList = mock(List.class); // Don't mock a type you don't own!
List two_mockedList = mock(List.class);

// stubbing appears before the actual execution
when(mockedList.get(0)).thenReturn("first");

// the following prints "first"
System.out.println(mockedList.get(0));
// the following prints "null" because get(999) was not stubbed
System.out.println(mockedList.get(999));


// Verification in order
InOrder inOrder = inOrder(one_mockedList, two_mockedList);

inOrder.verify(one_mockedList).add("one");
inOrder.verify(two_mockedList).add("two");

// Stubbing void methods
doThrow(new RuntimeException()).when(one_mockedList).clear();

// Exact number of times verification and argument matchers
verify(one_mockedList, times(3)).clear();
verify(one_mockedList, atLeastOnce()).add(anyObject());

// using mock object - it does not throw any "unexpected interaction" exception
one_mockedList.add("one");
one_mockedList.clear();

// selective, explicit, highly readable verification
verify(one_mockedList).add("one");
verify(one_mockedList).clear();
```

---

#### Mockito Annotations

 * @Mock
 * @InjectMocks
 * @RunWith(MockitoJUnitRunner.class)
 * @Captor

```java
@RunWith(MockitoJUnitRunner.class)
public class BusinessServicesMockTest {

  @org.mockito.Mockito.Mock
  DataRepository dataRepositoryMock;

  @InjectMocks
  BusinessService businessImpl;

  @Test
  public void testFindTheGreatestFromAllData() {
    when(dataRepositoryMock.retrieveAllData()).thenReturn(new int[] { 24, 15, 3 });
    assertEquals(24, businessImpl.findTheGreatestFromAllData());
  }

  @Test
  public void testFindTheGreatestFromAllData_ForOneValue() {
    when(dataRepositoryMock.retrieveAllData()).thenReturn(new int[] { 15 });
    assertEquals(15, businessImpl.findTheGreatestFromAllData());
  }

  @Test
  public void testFindTheGreatestFromAllData_NoValues() {
    when(dataRepositoryMock.retrieveAllData()).thenReturn(new int[] {});
    assertEquals(Integer.MIN_VALUE, businessImpl.findTheGreatestFromAllData());
  }
}

@Service
public class BusinessService {
  private DataRepository dataRepository;

  public BusinessService(DataRepository dataRepository) {
    super();
    this.dataRepository = dataRepository;
  }

  public int findTheGreatestFromAllData() {
    int[] data = dataRepository.retrieveAllData();
    int greatest = Integer.MIN_VALUE;

    for (int value : data) {
      if (value > greatest) {
        greatest = value;
      }
    }
    return greatest;
  }
}

@Repository
public class DataRepository {
  public int[] retrieveAllData() {
    // Some dummy data
    // Actually this should talk to some database to get all the data
    return new int[] { 1, 2, 3, 4, 5 };
  }
}
```

#### Unit Test launching the complete Spring Context using `@MockBean`

```java
@RunWith(SpringRunner.class)
@SpringBootTest
public class BusinessServicesMockSpringContextTest {

  @MockBean
  DataRepository dataRepositoryMock;

  @Autowired
  BusinessService businessImpl;

  @Test
  public void testFindTheGreatestFromAllData() {
    when(dataRepositoryMock.retrieveAllData()).thenReturn(new int[] { 24, 15, 3 });
    assertEquals(24, businessImpl.findTheGreatestFromAllData());
  }

  @Test
  public void testFindTheGreatestFromAllData_ForOneValue() {
    when(dataRepositoryMock.retrieveAllData()).thenReturn(new int[] { 15 });
    assertEquals(15, businessImpl.findTheGreatestFromAllData());
  }

  @Test
  public void testFindTheGreatestFromAllData_NoValues() {
    when(dataRepositoryMock.retrieveAllData()).thenReturn(new int[] {});
    assertEquals(Integer.MIN_VALUE, businessImpl.findTheGreatestFromAllData());
  }
}
```