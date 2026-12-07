# Phân tích và thiết kế: kho sách Fahasa

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) |      Kết quả in ra khi hợp lệ      | Thông báo trong các bẫy |
|-----------|---------------------|------------------------------------|-------------------------|
|     1     |        string       |            Danh sách sách          |         Không có        |
|     2     |        string       | Hiện thông tin cuốn sách mới thêm  | Mã trống, mã đã có, tên |
|           |                     |                                    |          trống          |
|     3     |        string       |     Hiển thị số cuốn còn lại       | Mã tra cứu không có     |
|           |                     |                                    |     hoặc quá tồn        |
|     4     |        string       | Hiển thị top 3 sách tồn nhiều nhất |         Không có        |
|   Menu    |        string       |           Thông tin menu           | Lựa chọn menu không hợp |
|           |                     |                                    |              lệ         |

## 2. Luồng chương trình
- Hệ thống khởi tạo danh sách sách bằng hàm make_books(), sau đó hiển thị menu.
- Người dùng chọn từ 1 đến 5.
- Chức năng 1: Hiển thị danh sách sách.
- Chức năng 2: Yêu cầu người dùng nhập mã. Mã đã có: in tên và số tồn, hỏi số lượng nhập thêm, cộng dồn. Mã mới: 
  hỏi tên, giá bán, số lượng rồi thêm vào cuối kho.
- Chức năng 3: Yêu cầu người dùng nhập mã sách và số lượng bán. Nếu thông tin hợp lệ thì bán cho khách hàng, nếu 
  mã không tồn tại hoặc số lượng quá tồn kho thì thông báo lỗi.
- Chức năng 4: Hiển thị top 3 sách tồn nhiều nhất. Nhiều trước; tồn bằng nhau thì giữ thứ tự trong kho. Thứ tự 
  của kho không được thay đổi sau khi xem top.
- Chức năng 5: Thoát chương trình.

## 3. Top 3 và thứ tự của kho; bộ nhớ phụ
- Vì sao không sắp xếp thẳng trên danh sách kho?
  - Thứ tự các đầu sách trong `books` phản ánh thứ tự lưu trữ/nhập kho của cửa hàng (và khi hai đầu sách có cùng số lượng tồn, thứ tự trong kho là tiêu chí giữ ổn định thứ tự hiển thị).
  - Nếu sắp xếp tại chỗ trên `books`, trật tự gốc của toàn bộ kho sẽ bị xáo trộn sau khi xem top 3, làm sai lệch góc nhìn danh sách kho ở các thao tác tiếp theo.
- Bộ nhớ phụ tiêu tốn theo n (số đầu sách):
  - Hàm `sorted(books, key=lambda b: -b[2])[:k]` tạo ra một danh sách tham chiếu mới có kích thước tối đa n phần tử (cùng trỏ tới các list con `book` có sẵn, không sao chép sâu từng phần tử), sau đó lát cắt `[:k]` giữ lại danh sách kết quả tối đa k tham chiếu (k = 3).
  - Do đó, bộ nhớ phụ phát sinh trong quá trình sắp xếp là O(n) con trỏ tham chiếu (và danh sách kết quả trả về có kích thước O(k) = O(1) với k = 3).

## 4. Big-O

| Chức năng | Big-O thời gian |                         Lý do                        |
|-----------|-----------------|------------------------------------------------------|
|     1     |       O(n)      |            Duyệt qua toàn bộ danh sách               |
|     1     |       O(n)      |  Duyệt qua tối đa n phần tử để kiểm tra mã tồn tại   |
|     1     |       O(n)      | Duyệt qua toàn bộ danh sách để tìm kiếm sách theo mã |
|     1     |       O(n)      |            Thuật toán sắp xếp danh sách              |