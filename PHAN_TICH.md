# Phân tích lỗi: lịch trực tài xế

## 1. Sơ đồ tham chiếu của make_board(3) (mã hiện tại)

List ngoài có 3 ô, nhưng cả 3 ô đều trỏ tới cùng một list con duy nhất

    board --> [ o_0 , o_1 , o_2 ]
                 \     |     /
                  v    v    v
                      [ ]    (cùng 1 list con)

Kiểm chứng: board[0] is board[1] trả về True

## 2. make_board sau khi sửa; kiểm chứng bằng is

    def make_board(days):
        return [[] for _ in range(days)]

Mỗi lần lặp tạo một list con mới riêng biệt nên board[0] is board[1] trả về False

## 3. Chạy tay remove_absent

Chạy remove_absent(["An", "Bình", "Chi", "Dũng", "Em"], ["Bình", "Chi"]) với mã hiện tại:

| Lượt | Chỉ số đang xét | Tên đang xét | List sau lượt |
|---|---|---|---|
| 1 | 0 | An | ["An", "Bình", "Chi", "Dũng", "Em"] |
| 2 | 1 | Bình | ["An", "Chi", "Dũng", "Em"] |
| 3 | 2 | Dũng | ["An", "Chi", "Dũng", "Em"] |
| 4 | 3 | Em | ["An", "Chi", "Dũng", "Em"] |

Lượt kế tiếp chỉ số là 4 bằng độ dài list nên vòng lặp dừng

Vì sao Chi bị bỏ qua: ở lượt 2, khi xóa "Bình" ở chỉ số 1 thì "Chi" bị dồn lùi về chỉ số 1, sang lượt 3 vòng lặp lại xét tiếp chỉ số 2 nên nhảy cóc qua "Chi"

## 4. Danh sách có tên trùng

Với drivers = ["An", "An", "Bình", "An"] và absent = ["An"], mã hiện tại trả về ["Bình", "An"] (vẫn còn sót một "An")

Lý do là lượt 1 xóa "An" đầu tiên làm "An" thứ hai dồn về chỉ số 0 nên bị bỏ qua, sau đó tới lượt gặp "An" cuối thì drivers.remove("An") lại đi xóa "An" ở đầu list nên chữ "An" ở cuối vẫn nằm lại

## 5. remove_absent sau khi sửa; kiểm chứng sửa tại chỗ; Big-O

    def remove_absent(drivers, absent):
        absent_set = set(absent)
        drivers[:] = [name for name in drivers if name not in absent_set]

Kiểm chứng sửa tại chỗ: lưu same = drivers trước khi gọi hàm, sau khi gọi xong kiểm tra same is drivers vẫn trả về True

Big-O: O(n + m) với n là số tài xế trong drivers và m là số người trong absent, do tạo set mất O(m) và lọc một lượt mất O(n)

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| drivers = ["An", "Bình", "Chi", "Dũng", "Em"], absent = ["Bình", "Chi"] (vắng 2 người liền nhau) | ["An", "Dũng", "Em"] | ["An", "Dũng", "Em"] |
| drivers = ["An", "An", "Bình", "An"], absent = ["An"] (tên trùng nhiều lần) | ["Bình"] | ["Bình"] |
| drivers = ["Bình"], absent = [] (không ai vắng) | ["Bình"] | ["Bình"] |
| drivers = ["An", "Bình"], absent = ["An", "Bình"] (cả danh sách vắng) | [] | [] |
