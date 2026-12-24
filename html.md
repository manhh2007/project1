html: giữa các phần tử, các dấu cách, hay dấu xuống dòng ( trong editor) thì khi hiển thị ra html sẽ là 1 dấu cách

ol ( reversed , type , start )

------------------------------------------------------------------------

<a>

1.href 

href || href = "" : load lại trang (= f5)

href = "#"        : di chuyển lên đầu trang

href = tel:sdt

href = mailto:example@gmail.com?cc=\[email]\&bcc=\[email]\&subject=\[content]\&body=\[content]

2\. target

\_self (default): mở link ở trang hiện tại

\_blank : mở link trong tab mới

\------------------------------------------------------------------------

<figure>: đánh dấu tài liệu ( ảnh, biểu đồ, ....), dùng để bọc ngoài thẻ img

<figcaption>: dùng để chú thích hình ảnh ( luôn đặt trong <figure>, trước hoặc sau <img> )



\-----------------------------------------------------------------------

inline:

\- ko bắt đầu ở dòng mới

\- các kích thước liên quan đến chiều dọc (block) có thể set nhưng ko được hiển thị ra (ko gây ảnh hưởng đến bố cục, các phần tử khác), nếu set background sẽ rõ, gây ra hiện tượng overlap. 

\- width = content (take up as much as necessary)

block: 

\- bắt đầu ở dòng mới

\- width chiếm hết width thẻ cha, height = content

inline - block

\- ko bắt đầu ở dòng mới

\- có thể set các thuộc tính kích thước





\-----------------------------------------------------------------------

**display | opacity | visibility**



|Thuộc tính|display|opacity|visibility|
|-|-|-|-|
|Chiếm không gian|❌|✅|✅|
|Tương tác|❌|✅|❌|
|Ẩn phần tử con|✅|✅|✅|
|Thừa kế|❌|❌|✅|
|Hiển thị phần tử con|❌|❌|✅|
|Hỗ trợ animation|❌|✅|✅|

\-----------------------------------------------------------------------------------------------
CSS selector:
1. name1.name2: chọn phần tử có class chứa name1 và name2
2. name1 .name2: chọn phần tử có class 2 là con của class 1
3. div > p: chọn thẻ p là thẻ con trực tiếp của div ( con cấp 1 )
4. div p: chọn tất cả thẻ p là con của thẻ div
5. div + p: chọn thẻ p duy nhất đứng sau thẻ div
6. div ~ p: chọn tất cả thẻ p đứng sau thẻ div ( p và div cùng thẻ cha )
7. div, p: chọn tất cả thẻ p và thẻ div








