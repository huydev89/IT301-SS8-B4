PHÂN TÍCH VÀ THIẾT KẾ

1. Input / Output
- has_loop_v1(head), has_loop_v2(head): vào head -> True nếu lặp vòng, False nếu tới None (rỗng, 1 node thường, trùng value -> False; tự trỏ hoặc nối vòng -> True).
- count_message(head): vào head -> "Danh sách phát có <k> bài." (rỗng -> đang trống; lặp -> không thể đếm).

2. Giải pháp 1 (set lưu id node - has_loop_v1)
Duyệt từng node, nếu id(cur) đã có trong set thì trả True, chưa có thì thêm vào set, tới None trả False.
Mã giả: seen = set(); cur = head; khi cur != None: nếu id(cur) trong seen trả True; seen.add(id(cur)); cur = cur.next; trả False.

3. Giải pháp 2 (hai con trỏ slow/fast - has_loop_v2)
slow đi 1 bước, fast đi 2 bước. Gặp None trả False; nếu có vòng lặp thì fast đuổi kịp slow (slow is fast) -> trả True.
Mã giả: slow = fast = head; khi fast và fast.next != None: slow = slow.next; fast = fast.next.next; nếu slow is fast trả True; trả False.

4. So sánh và chọn
- Thời gian: cả hai O(n). Bộ nhớ: GP1 O(n) (10.000 bài nhớ 10.000 id), GP2 O(1) (2 con trỏ).
- Chọn GP2 (has_loop_v2) cho count_message vì O(n) thời gian và chỉ tốn O(1) bộ nhớ phụ.

5. Chạy tay
- GP1 bình thường: cur qua ZM001..ZM005 (seen có 5 id) -> None -> False.
- GP1 lặp ZM003: thêm ZM001..ZM005 -> cur tới ZM003 đã có trong seen -> True.
- GP2 bình thường: (ZM002, ZM003) -> (ZM003, ZM005) -> fast.next là None -> False.
- GP2 lặp ZM003: (ZM002, ZM003) -> (ZM003, ZM005) -> (ZM004, ZM004) -> slow is fast -> True.
