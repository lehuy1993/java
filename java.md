**1. Class và Object khác nhau như thế nào?**



Class: là khuôn (template) mô tả thuộc tính (fields) và hành vi (methods). Ví dụ class Person { String name; int age; void walk() { ... } }.



Object: là thực thể (instance) tạo từ class, có trạng thái (giá trị cụ thể của fields). Ví dụ new Person("An", 20) là một object.



Tóm lại: Class = định nghĩa, Object = thực thể chạy được.



**2. Constructor là gì? Có những loại nào?**



Constructor: phương thức đặc biệt dùng khởi tạo object, cùng tên với class, không có kiểu trả về.

Tại sao cần Constructor?



Khởi tạo giá trị ban đầu cho đối tượng một cách tự động.

Đảm bảo tính toàn vẹn dữ liệu: Bạn có thể bắt buộc truyền các giá trị cần thiết khi tạo đối tượng.

Giúp mã ngắn gọn và dễ bảo trì: Không cần gọi nhiều phương thức set sau khi tạo đối tượng.

Hỗ trợ tính đóng gói và an toàn: Bạn có thể kiểm tra dữ liệu ngay lúc khởi tạo.



Các loại phổ biến:



Default constructor: trình biên dịch tạo nếu không khai báo constructor nào (không có tham số).



No-arg constructor: constructor do dev tự viết, không tham số.



Parameterized constructor: có tham số để khởi tạo fields.



Copy constructor: Java không có sẵn, nhưng dev có thể tự viết public Person(Person other) { ... }.



Private constructor: dùng cho pattern như Singleton (chặn tạo object từ ngoài).



Constructor chaining: gọi constructor khác trong class bằng this(...).



**3. Overloading và Overriding khác nhau thế nào?**



**Overloading** (nạp chồng phương thức):

Định nghĩa: Có nhiều phương thức cùng tên trong cùng một class, nhưng khác nhau về tham số (số lượng hoặc kiểu dữ liệu).

Thời điểm: Xảy ra compile-time (biên dịch).

Mục đích: Tăng tính tiện lợi, cho phép cùng một tên phương thức xử lý nhiều kiểu dữ liệu.

Ví dụ: void print(int), void print(String).



**Overriding** (ghi đè phương thức):



Subclass cung cấp implementation mới cho method cùng chữ ký đã được khai báo trong superclass.



Là runtime polymorphism (gọi theo kiểu thực thể lúc chạy — dynamic dispatch).



Điều kiện: method của superclass phải không private/final/static (static không thể override).



Sử dụng @Override để rõ ràng.



**4. Interface khác Abstract Class như thế nào?**



**Interface**:



Từ Java 8, có thể chứa default methods (có implementation), static methods, và private methods (từ Java 9).



Không chứa trạng thái (không có instance fields), chỉ chứa public static final constants.



Lớp có thể implements nhiều interface → hỗ trợ đa kế thừa kiểu giao diện.



**Abstract class**:



Có thể chứa fields (trạng thái), constructor, non-abstract methods và abstract methods.



Một class chỉ extends một abstract class (Java không hỗ trợ multiple inheritance của classes).



Khi dùng cái nào:



Dùng interface khi bạn muốn định nghĩa hợp đồng thuần (behavior) và cho phép nhiều implementers.



Dùng abstract class khi muốn chia sẻ code và trạng thái giữa các subclass.



Tóm tắt: interface = hợp đồng, abstract = nửa hoàn chỉnh + có thể lưu trạng thái.



**5. Từ khóa this và super khác gì nhau?**



**this**:



Tham chiếu tới instance hiện tại (object đang được xử lý).



Dùng để truy cập fields/methods của class hiện tại, phân biệt với biến cục bộ cùng tên, hay gọi constructor khác của cùng class (this(...)).



**super**:



Tham chiếu tới phần superclass của object hiện tại.



Dùng để truy cập method/field của superclass (ví dụ super.method()), hoặc gọi constructor của superclass (super(...)) — phải là dòng đầu tiên trong constructor.



**6. static là gì? static variable, static method?**



static thuộc về class, không thuộc về instance.



static variable (class variable): một bản sao dùng chung cho tất cả instance. ClassName.var.



static method: phương thức có thể gọi mà không cần tạo object (ClassName.method()); không thể truy cập trực tiếp instance fields/methods (trừ khi có reference).



Dùng cho utility methods, constants, cache dùng chung...



**7. String Pool là gì và hoạt động thế nào?**



String Pool (intern pool): vùng bộ nhớ duy trì các literal String để tái sử dụng.



Khi bạn viết "abc" trong mã, JVM lưu một bản trong pool. Nếu có thêm literal "abc", nó tham chiếu tới cùng object trong pool.



new String("abc") tạo object mới trên heap, không dùng pool (trừ khi gọi intern()).



intern() — nếu pool đã có chuỗi tương đương, trả về reference trong pool; nếu chưa thì thêm vào pool và trả về reference đó.



Ví dụ:



String a = "hi";

String b = "hi";

a == b; // true (cùng reference trong pool)

String c = new String("hi");

c == a; // false

c.intern() == a; // true



**9. So sánh String vs StringBuilder vs StringBuffer**



String:



Immutable.



Tốt khi chuỗi không thay đổi nhiều.



StringBuilder:



Mutable, không đồng bộ (non-synchronized) → không an toàn thread nhưng nhanh.



Dùng khi thao tác nối chuỗi nhiều trong single-thread.



StringBuffer:



Mutable, synchronized (thread-safe) → chậm hơn StringBuilder.



Dùng nếu cần an toàn thread cho thao tác chuỗi.



Tóm tắt: nếu nhiều phép nối trong 1 thread → StringBuilder; nếu đa thread cần đồng bộ hóa → StringBuffer; nếu chuỗi cố định → String.



**10. hashCode() dùng để làm gì?**



hashCode() trả về một số nguyên (hash) dùng bởi các cấu trúc dữ liệu dựa trên hash (HashMap, HashSet, Hashtable...) để phân bucket nhanh.



Quy tắc quan trọng: nếu a.equals(b) thì a.hashCode() == b.hashCode() phải đúng. Ngược lại (hash bằng nhưng equals false) vẫn có thể xảy ra (collision) — phải xử lý bằng equals.



hashCode() tối ưu giúp hiệu suất lookup tốt hơn.



**11.  List**



Đặc điểm:

Cho phép nhiều null

Lưu trữ các phần tử theo thứ tự (index).

Cho phép phần tử trùng lặp.

Có thể truy cập phần tử bằng chỉ số (index).

List<E>



Ví dụ triển khai: ArrayList, LinkedList.

Khi dùng: Khi bạn cần giữ thứ tự và cho phép giá trị trùng lặp.

List<String> list = new ArrayList<>();

list.add("A");

list.add("B");

list.add("A"); // Cho phép trùng lặp



**12. Set**



Đặc điểm:

HashSet cho 1 null, TreeSet không cho

Không cho phép phần tử trùng lặp.

Không đảm bảo thứ tự (trừ LinkedHashSet hoặc TreeSet).

Set<E>



Ví dụ triển khai: HashSet, LinkedHashSet, TreeSet.

Khi dùng: Khi bạn cần tập hợp các giá trị duy nhất.

Set<String> set = new HashSet<>();

set.add("A");

set.add("B");

set.add("A"); // Bị bỏ qua vì trùng lặp



**13. Map**

Đặc điểm:



Lưu trữ dữ liệu dưới dạng key-value.

Key là duy nhất, nhưng value có thể trùng lặp.

Không thuộc Collection nhưng là một phần của framework.



Ví dụ triển khai: HashMap, LinkedHashMap, TreeMap.

Khi dùng: Khi bạn cần ánh xạ (mapping) giữa một khóa và một giá trị.

Map<Integer, String> map = new HashMap<>();

map.put(1, "A");

map.put(2, "B");

map.put(1, "C"); // Ghi đè giá trị của key 1



**14. ArrayList**

Cấu trúc: Dựa trên mảng động.

Đặc điểm:

Truy cập phần tử theo index rất nhanh (O(1)).

Thêm/xóa ở cuối danh sách nhanh (amortized O(1)).

Thêm/xóa ở giữa hoặc đầu danh sách chậm (O(n)) vì phải dịch chuyển phần tử.

Khi dùng: Khi bạn cần truy cập ngẫu nhiên nhanh và ít thao tác chèn/xóa giữa danh sách.



List<String> list = new ArrayList<>();

list.add("A");

list.add("B");

90% trường hợp dùng ArrayList là đủ và nhanh hơn.



**15.LinkedList**

Cấu trúc: Dựa trên danh sách liên kết kép (doubly linked list).

Đặc điểm:

Truy cập theo index chậm (O(n)) vì phải duyệt từ đầu.

Thêm/xóa ở đầu hoặc giữa nhanh (O(1) nếu có con trỏ).

Tốn thêm bộ nhớ cho node và con trỏ.

Khi dùng: Khi bạn cần thêm/xóa nhiều ở giữa hoặc đầu danh sách, không quan trọng truy cập ngẫu nhiên.



**16) HashSet vs TreeSet**



**HashSet**



Dưới nền là một HashMap (object làm key, value là một dummy).



Không sorted, phép truy vấn O(1) average.



Cho phép phần tử null (chỉ một lần).



**TreeSet**



Dưới nền là TreeMap (Red-Black tree).



**Sorted** (theo Comparable hoặc Comparator cung cấp).



Các thao tác like add/remove/contains O(log n).



Không cho phép phần tử null (vì không thể so sánh).



Chọn **HashSet** cho hiệu năng, **TreeSet** nếu cần thứ tự/sort.



**17. Generics là gì?**

Cơ chế cho phép class/method/interface hoạt động với kiểu dữ liệu tổng quát (type parameter).



Ví dụ: List<String>, Map<K,V>, class Box<T> { T value; }.



Lợi ích:



Type safety tại compile-time (giảm cast runtime).



Reusable code cho nhiều kiểu.





/ Ví dụ với List

List<String> list = new ArrayList<>();

list.add("Hello");

// Không cần ép kiểu khi lấy phần tử

String str = list.get(0);

Nếu không dùng Generics:



List list = new ArrayList();

list.add("Hello");

String str = (String) list.get(0); // Phải ép kiểu



**18. static method dùng khi nào? Ưu/nhược điểm?**



**Static method trong lập trình hướng đối tượng (OOP) là một phương thức thuộc về class chứ không thuộc về instance (đối tượng). Điều này có nghĩa là bạn có thể gọi phương thức đó mà không cần tạo đối tượng của class.**



 

class MathUtils {

    public static int add(int a, int b) {

        return a + b;

    }

}



System.out.println(MathUtils.add(3, 5));



**19. final (class, method, variable) nghĩa là gì?**

**1. final với Class**



**Ý nghĩa: Class được khai báo là final không thể bị kế thừa.**

**Mục đích: Ngăn chặn việc tạo subclass để đảm bảo tính toàn vẹn hoặc bảo mật.**



**2. final với Method**



**Ý nghĩa: Phương thức final không thể bị override trong subclass.**

**Mục đích: Giữ nguyên hành vi của phương thức, tránh bị thay đổi trong kế thừa.**

 3. final với Variable



Ý nghĩa: Biến final chỉ được gán giá trị một lần (sau khi khởi tạo thì không thể thay đổi).

Mục đích: Tạo hằng số hoặc đảm bảo giá trị không bị thay đổi.



**20. Exception checked và unchecked khác nhau thế nào?**



 1. Checked Exception



Định nghĩa: Là những exception mà compiler bắt buộc bạn phải xử lý (bằng try-catch hoặc khai báo throws).

Đặc điểm:



Kiểm tra tại compile-time.

Thường liên quan đến ngoại cảnh (I/O, file, network).



2\. Unchecked Exception



Định nghĩa: Là những exception mà compiler không bắt buộc phải xử lý.

Đặc điểm:



Kiểm tra tại runtime.

Thường do lỗi logic hoặc bug trong code.



**21. throw và throws khác nhau thế nào?**

throw → tự tay ném một quả bom (ngoại lệ).

throws → cảnh báo mọi người rằng "phương thức này có thể phát nổ (ném ngoại lệ), cẩn thận bắt nó nhé!".



1\. throw



Ý nghĩa: Dùng để ném (throw) một exception cụ thể trong phần thân của phương thức.

Vị trí: Bên trong method hoặc block code.

throw new ExceptionType("Message");



2\. throws



Ý nghĩa: Dùng để khai báo rằng phương thức có thể ném ra exception (để caller biết và xử lý).

Vị trí: Trong khai báo phương thức (sau danh sách tham số).





public void readFile() throws IOException {

&nbsp;   \*\*FileReader fr = new FileReader("file.txt");\*\*


}



**22. try-with-resources là gì?**

Nó đảm bảo rằng các tài nguyên được mở trong khối try sẽ tự động được đóng sau khi khối kết thúc, dù có xảy ra exception hay không.

Giúp tránh lỗi resource leak (rò rỉ tài nguyên) và làm code gọn hơn so với việc dùng try-finally.





try (ResourceType resource = new ResourceType()) {

&nbsp;   \*\*// Sử dụng resource\*\*


} catch (Exception e) {

&nbsp;   \*\*e.printStackTrace();\*\*


}



**23. Thread-safe là gì?**

Thread-safe (an toàn luồng) là tính chất của một đoạn code, class, method hoặc cấu trúc dữ liệu mà có thể được nhiều thread truy cập đồng thời mà KHÔNG gây ra lỗi, dữ liệu bị hỏng (data corruption), hoặc hành vi không xác định (undefined behavior).

Nói đơn giản:

Thread-safe = Dù có 100 thread cùng chạy vào cùng lúc → kết quả vẫn đúng 100% như khi chỉ có 1 thread chạy



Không bao giờ dùng HashMap/ArrayList làm biến toàn cục (static/instance) nếu có nhiều thread.



**24. Sự khác nhau giữa synchronized method và synchronized block.**

1\. synchronized method



Khi bạn khai báo một phương thức với từ khóa synchronized, toàn bộ phương thức sẽ được đồng bộ hóa.

Điều này có nghĩa là:



Chỉ một thread có thể truy cập phương thức đó tại một thời điểm.

Lock được đặt trên đối tượng hiện tại (this) nếu là instance method, hoặc trên class object nếu là static method.



&nbsp;2. synchronized block



Cho phép bạn đồng bộ hóa một phần code trong phương thức, thay vì toàn bộ.

Bạn có thể chỉ định đối tượng làm khóa (lock object).



Synchronized method: đơn giản, tiện khi toàn bộ phương thức cần đồng bộ.

Synchronized block: linh hoạt, hiệu suất cao hơn, nên dùng trong hầu hết các trường hợp thực tế (đặc biệt trong ứng dụng đa luồng phức tạp).



=> Ưu tiên dùng synchronized block trừ khi code cực kỳ đơn giản và bạn chắc chắn muốn khóa toàn bộ phương thức.



**25. Deadlock là gì? Ví dụ tình huống xảy ra deadlock.**



Deadlock là một tình huống trong lập trình đa luồng (multithreading) khi hai hoặc nhiều thread bị chặn vĩnh viễn vì mỗi thread đang chờ tài nguyên mà thread khác đang giữ, và không có thread nào giải phóng tài nguyên đó.



Deadlock xảy ra khi đồng thời thỏa mãn 4 điều kiện Coffman (cần tất cả 4 mới xảy ra deadlock):



**Mutual Exclusion (Loại trừ lẫn nhau)**: Ít nhất một tài nguyên chỉ có thể được giữ bởi một thread tại một thời điểm (lock).

**Hold and Wait (Giữ và chờ)**: Thread đang giữ ít nhất một lock và đang chờ lấy thêm lock khác.

**No Preemption (Không chiếm đoạt)**: Lock chỉ có thể được giải phóng tự nguyện bởi thread đang giữ nó, không thể cưỡng chế lấy.

**Circular Wait (Chờ vòng)**: Có một chuỗi vòng các thread, mỗi thread chờ lock mà thread kế tiếp đang giữ.



**26. Optional trong Java dùng để làm gì?**



Optional trong Java được giới thiệu từ Java 8 và được dùng để tránh lỗi NullPointerException bằng cách cung cấp một cách an toàn để xử lý giá trị có thể là null.

Các phương thức quan trọng của Optional( search)





**27. Stream API: intermediate vs terminal operation**



**1. Intermediate Operations**



Đặc điểm:



Trả về một Stream mới (cho phép chaining).

Lazy: Không thực sự thực thi ngay, chỉ thiết lập pipeline.

Chỉ chạy khi có một terminal operation được gọi.





Ví dụ phổ biến:



map(), filter(), sorted(), distinct(), limit(), skip()



**2. Terminal Operations**



Đặc điểm:



Kết thúc pipeline và thực sự thực thi các intermediate operations.

Trả về kết quả không phải Stream (ví dụ: giá trị, collection, hoặc void).





Ví dụ phổ biến:



collect(), forEach(), reduce(), count(), findFirst(), anyMatch()



**Intermediate**"Tôi biến đổi stream, trả lại stream mới, chưa chạy gì cảa

"**Terminal**"Tôi là ông trùm cuối, tôi ra lệnh thì tất cả mới chạy!"





**Intermediate (lazy, chain được)       Terminal (eager, kết thúc stream)**

**-------------------------------       ---------------------------------**

filter()                              collect() / toList()

map()                                 forEach()

flatMap()                             count()

distinct()                            findFirst() / findAny()

sorted()                              anyMatch() / allMatch() / noneMatch()

limit() / skip()                      reduce()

peek()                                 min() / max()



**Minh họa trực quan (rất quan trọng!)**

List<String> names = Arrays.asList("Anh", "Binh", "Cuc", "An");



names.stream()

&nbsp;    .filter(s -> s.length() > 3)    // intermediate → lazy, chưa chạy

&nbsp;    .map(String::toUpperCase)       // intermediate → lazy

&nbsp;    .sorted()                       // intermediate → lazy

&nbsp;    .forEach(System.out::println);  // terminal → BÂY GIỜ MỚI CHẠY THẬT!



**Một stream chỉ được dùng 1 terminal operation duy nhất.**

**Quy tắc vàng:**

**Stream = dùng 1 lần rồi chết**

**List/Set = dùng cả đời**



**28. Lambda expression là gì?**

Lambda expression = cách viết hàm vô danh (anonymous function) ngắn gọn, sạch sẽ, thay thế cho Anonymous Inner Class dài dòng từ Java 7 trở về trước.

Nó được giới thiệu từ Java 8 cùng với Stream API và Functional Interface.



Cú pháp Lambda cơ bản

(tham\_số) -> biểu\_thức

hoặc

(tham\_số) -> { nhiều\_dòng\_code; return kết\_quả; }



**Trước (Anonymous Class):**

// Muốn sort danh sách theo độ dài tên

List<String> names = Arrays.asList("Anh", "Binh", "Cuc", "An");



Collections.sort(names, new Comparator<String>() {

&nbsp;   @Override

&nbsp;   public int  compare(String a, String b) {

&nbsp;       return a.length() - b.length();

&nbsp;   }

});



**Sau Java 8 – Dùng Lambda (ngắn, đẹp)**

List<String> names = Arrays.asList("Anh", "Binh", "Cuc", "An");



names.sort((a, b) -> a.length() - b.length());



**29.Functional interface là gì?**



Functional Interface (giao diện hàm) = một interface chỉ có đúng 1 phương thức abstract (phương thức phải implement).

Chính vì chỉ có 1 method duy nhất nên Java 8+ cho phép bạn dùng lambda expression để implement nó một cách siêu ngắn gọn.

là nền tảng cho Lambda Expression và Method Reference.





**30.Serialization là gì? Khi nào cần?**

**Serialization = biến một object thành chuỗi byte (dạng nhị phân) để có thể:**



**Lưu ra file**

**Gửi qua mạng (socket, REST, message queue…)**

**Lưu vào Redis, database, session…**



**Ngược lại: Deserialization = từ chuỗi byte → khôi phục lại thành object như cũ.**
Serializable = cách Java cũ để biến object thành byte

Hiện nay chỉ cần khi làm việc với hệ thống Java cũ (RMI, session file, socket thuần…)

Còn lại 95% trường hợp → dùng JSON (Jackson) là chuẩn, sạch, hiện đại hơn rất nhiều



class User implements Serializable {

&nbsp;   String name = "Nguyễn Văn A";

&nbsp;   int age = 25;

&nbsp;   String password = "123456";   // tạm thời

}



User user = new User();



// Serialization → lưu ra file

ObjectOutputStream oos = new ObjectOutputStream(new FileOutputStream("user.dat"));

oos.writeObject(user);   // ← object thành byte, lưu vào file



// Deserialization → đọc lại từ file

ObjectInputStream ois = new ObjectInputStream(new FileInputStream("user.dat"));

User user2 = (User) ois.readObject();   // ← byte thành object

System.out.println(user2.name); // → in ra: Nguyễn Văn A



**31. JVM memory model gồm những vùng nào (Heap, Stack, Metaspace)?**

Heap: Tất cả object và array mà chương trình tạo bằng new, Khi JVM khởi động → chết khi JVM shutdown, Nơi hay bị OutOfMemoryError: Java heap space

Metaspace:  Class metadata (tên class, method, field, bytecode, constant pool…), JVM khởi động → chết khi JVM shutdown

Stack - Biến local (primitive + reference) 

\- Tham chiếu đến object trên Heap

\- Frame của method (parameter, return address…)



Lỗi StackOverflowError khi đệ quy sâu hoặc thread stack đầy



“JVM memory gồm 3 vùng chính mà lập trình viên hay cấu hình:



Heap: lưu object → -Xmx/-Xms

Stack: mỗi thread 1 stack → -Xss

Metaspace: lưu class metadata → -XX:MaxMetaspaceSize (Java 8+ thay PermGen)”



**32. Java memory leak xảy ra như thế nào?**

Memory Leak trong Java = object vẫn còn được tham chiếu (reference) → GC không dọn được → Heap đầy dần → OutOfMemoryError, dù bạn nghĩ nó đã “hết vòng đời”.

