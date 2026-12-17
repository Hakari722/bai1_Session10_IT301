# Phân tích lỗi: chồng thùng hàng trên kệ

## 1. Chạy tay kịch bản (mã hiện tại)

| Thao tác | `_items` sau thao tác | Trả về |
|---|---|---|
| `push("TH01")` | `["TH01"]` | `None` |
| `push("TH02")` | `["TH01", "TH02"]` | `None` |
| `push("TH03")` | `["TH01", "TH02", "TH03"]` | `None` |
| `peek()` | `["TH01", "TH02", "TH03"]` | `"TH01"` |
| `pop()` | `["TH02", "TH03"]` | `"TH01"` |
| `size()` | `["TH02", "TH03"]` | `2` |
| `peek()` | `["TH02", "TH03"]` | `"TH02"` |
| `pop()` | `["TH03"]` | `"TH02"` |
| `pop()` | `[]` | `"TH03"` |
| `is_empty()` | `[]` | `True` |
| `peek()` (khi rỗng) | `[]` | Lỗi `IndexError: list index out of range` |

Trong mã hiện tại, thùng **`TH01`** (nằm ở chỉ số `0`, đặt vào đầu tiên) bị coi nhầm là "trên cùng".

## 2. Đỉnh ở đầu hay cuối list; `push` và `pop`

- Mã hiện tại đang dùng `push` ở **cuối list** (`append`), nhưng `pop` và `peek` lại lấy ở **đầu list** (`pop(0)`, `_items[0]`). Hai thao tác **không** làm việc ở cùng một đầu (đây là cơ chế hàng đợi FIFO, vào trước ra trước).
- Để có tính chất **vào sau, ra trước (LIFO)**, `push`, `pop` và `peek` bắt buộc phải thao tác ở **cùng một đầu** — cụ thể nên đặt đỉnh ở **cuối list** (`append`, `pop()`, `_items[-1]`) để đạt $O(1)$.

## 3. Số tham chiếu dịch; Big-O trước và sau khi sửa

- Với chồng $n$ thùng, `self._items.pop(0)` của mã hiện tại phải dịch **$n - 1$** tham chiếu sang trái.
- Để lấy hết cả chồng $n$ thùng, tổng số tham chiếu phải dịch là:
  $$(n - 1) + (n - 2) + \dots + 1 + 0 = \frac{n(n - 1)}{2}$$
- **Big-O của `pop()`:**
  - Trước khi sửa: **$O(n)$** cho một lần `pop()`, dẫn đến **$O(n^2)$** khi lấy hết cả chồng.
  - Sau khi sửa (`self._items.pop()`): **$O(1)$** cho một lần `pop()`, và **$O(n)$** khi lấy hết cả chồng.

## 4. `peek` trên chồng rỗng

- Mã hiện tại gọi thẳng `return self._items[0]` mà không kiểm tra rỗng, nên khi `_items` rỗng Python ném lỗi mặc định `IndexError: list index out of range`.
- Sửa theo đặc tả:

```python
def peek(self):
    if self.is_empty():
        raise IndexError("ngăn xếp rỗng")
    return self._items[-1]
```

## 5. Các thứ tự lấy ra có thể với 3 thùng

Khi xếp (`push`) lần lượt `TH01`, `TH02`, `TH03` và có thể lấy (`pop`) xen kẽ, có **5** thứ tự lấy ra hợp lệ:

1. `TH01, TH02, TH03` (`push TH01 -> pop -> push TH02 -> pop -> push TH03 -> pop`)
2. `TH01, TH03, TH02` (`push TH01 -> pop -> push TH02 -> push TH03 -> pop -> pop`)
3. `TH02, TH01, TH03` (`push TH01 -> push TH02 -> pop -> pop -> push TH03 -> pop`)
4. `TH02, TH03, TH01` (`push TH01 -> push TH02 -> pop -> push TH03 -> pop -> pop`)
5. `TH03, TH02, TH01` (`push TH01 -> push TH02 -> push TH03 -> pop -> pop -> pop`)

*(Thứ tự `TH03, TH01, TH02` không thể xảy ra.)*

**Thứ tự `TH01, TH02, TH03` có xảy ra được không?** **Có**, khi nhân viên xếp từng thùng lên rồi lấy ra ngay trước khi xếp thùng tiếp theo.

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Chồng rỗng: `BoxStack()`, gọi `peek()`, `pop()` | Đều báo `IndexError("ngăn xếp rỗng")` | Đúng như mong đợi |
| Chồng 1 thùng: `push("TH01")`, `peek()`, `pop()`, `is_empty()` | `peek() == "TH01"`, `pop() == "TH01"`, `is_empty() is True` | Đúng như mong đợi |
| `push` sau khi `pop`: `push("A")`, `push("B")`, `pop()`, `push("C")`, `peek()` | `pop() == "B"`, `peek() == "C"`, `size() == 2` | Đúng như mong đợi |
| `peek` liên tiếp 2 lần: `push("A")`, `push("B")`, `peek()`, `peek()` | Cả hai lần đều trả `"B"`, `size() == 2` | Đúng như mong đợi |

## 7. Nếu đổi sang cài ngăn xếp bằng chuỗi nút

- Đỉnh nên đặt ở **`head`**, vì cả thao tác thêm đầu (`push`) và xóa đầu (`pop`) trên danh sách liên kết đơn đều thực hiện trong **$O(1)$** (nếu đặt đỉnh ở `tail`, khi `pop` sẽ phải duyệt từ `head` để tìm nút đứng trước `tail`, mất $O(n)$).
- Mã của **máy quét không phải sửa gì**, miễn là lớp `BoxStack` vẫn giữ đúng giao diện ADT (`push`, `pop`, `peek`, `is_empty`, `size` và lỗi `IndexError("ngăn xếp rỗng")`).
