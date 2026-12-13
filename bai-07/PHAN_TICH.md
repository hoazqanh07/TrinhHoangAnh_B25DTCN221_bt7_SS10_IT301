# Phân tích lỗi: hàng yêu cầu hỗ trợ dùng deque

## 1. Chạy tay kịch bản (mã hiện tại)

| Thao tác | waiting (trái → phải) | Trả về |
|---|---|---|
| `add("YC01")` | `['YC01']` | `None` |
| `add("YC02")` | `['YC01', 'YC02']` | `None` |
| `add("YC03")` | `['YC01', 'YC02', 'YC03']` | `None` |
| `add_urgent("GAP1")` | `['YC01', 'YC02', 'YC03', 'GAP1']` | `None` |
| `serve()` (lần 1) | `['YC01', 'YC02', 'YC03']` | `'GAP1'` |
| `serve()` (lần 2) | `['YC01', 'YC02']` | `'YC03'` |
| `serve()` (lần 3) | `['YC01']` | `'YC02'` |
| `add("YC04")` | `['YC01', 'YC04']` | `None` |
| `serve()` (lần 4) | `['YC01']` | `'YC04'` |
| `serve()` (lần 5) | `[]` | `'YC01'` |
| `serve()` (lần 6) | `[]` | Lỗi `IndexError` |

ADT đang hoạt động: **Stack (ngăn xếp - LIFO)** do cùng thêm cuối (`append`) và lấy cuối (`pop`).

## 2. Vì sao GAP1 vẫn ra đầu tiên

`add_urgent("GAP1")` dùng `append` nên đẩy `"GAP1"` vào cuối phải, ngay sau đó `serve()` gọi `pop()` lấy phần tử cuối phải nên `"GAP1"` chỉ ra trước do tình cờ thêm vào sau cùng. Nếu thêm một yêu cầu thường sau `"GAP1"` (ví dụ `add("YC05")`), `"YC05"` sẽ nằm sau `"GAP1"` và bị `pop()` lấy ra phục vụ trước.

## 3. Sửa serve, add_urgent; hai yêu cầu gấp

- Đổi `add_urgent` thành `self.waiting.appendleft(code)` (thêm đầu trái) và `serve` thành `self.waiting.popleft()` (lấy đầu trái), giữ `add` là `append` (thêm cuối phải).
- Với hai yêu cầu gấp `G1` rồi `G2`: `add_urgent("G1")` đưa `G1` lên đầu, `add_urgent("G2")` chèn `G2` vào đầu trái đứng trước `G1`. Khi `serve()`, `G2` được phục vụ trước `G1`, đúng với đặc tả yêu cầu gấp đến sau đứng trước.

## 4. Hàng rỗng

Trong `serve()`, thêm kiểm tra `if not self.waiting: return None` trước khi `popleft()`. Không được ghi `None` vào `recent` vì `recent` chỉ lưu mã các yêu cầu thực tế đã phục vụ; lưu `None` sẽ làm trôi mất lịch sử thật khi nhân viên bấm nhầm lúc rảnh.

## 5. recent với maxlen

- Với `deque(maxlen=3)` và `appendleft(code)`, khi đã có 3 mã và thêm mã mới vào đầu trái, phần tử cũ nhất nằm ở cuối bên phải tự động bị đẩy ra.
- Nếu đổi sang `self.recent.append(code)` (mới nhất nằm cuối phải, cũ nhất đầu trái tự bị đẩy), `recent_list()` phải đổi thành `return list(reversed(self.recent))` để vẫn trả về mới nhất trước.

## 6. Bộ dữ liệu thử

| Chuỗi thao tác | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| `serve()`, `serve()`, `recent_list()` (hàng rỗng) | `None`, `None`, `[]` | `None`, `None`, `[]` |
| `add_urgent("G1")`, `add_urgent("G2")`, `serve()`, `serve()` | `'G2'`, `'G1'` | `'G2'`, `'G1'` |
| `add` `Y1..Y5`, gọi `serve()` 5 lần, `recent_list()` | `['Y5', 'Y4', 'Y3']` | `['Y5', 'Y4', 'Y3']` |
| `add("A")`, `add_urgent("U1")`, `serve()`, `add("B")`, `serve()`, `serve()` | `'U1'`, `'A'`, `'B'` | `'U1'`, `'A'`, `'B'` |

## 7. Độ phức tạp (Big-O)

- `add`: $O(1)$ (`append` cuối deque).
- `add_urgent`: $O(1)$ (`appendleft` đầu deque).
- `serve`: $O(1)$ (kiểm tra rỗng, `popleft` và `appendleft` đều hằng số).
- `recent_list`: $O(1)$ (copy tối đa 3 phần tử cố định sang list).