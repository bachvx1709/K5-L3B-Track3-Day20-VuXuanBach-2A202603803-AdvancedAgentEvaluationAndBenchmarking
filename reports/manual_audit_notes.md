# Ghi chú Audit Thủ công (Manual Audit Notes) — Checkpoint 0

> Thực hiện đọc tay các trajectory từ `calibration/retail_60_trajectories.jsonl` trước khi viết detector cho Block 1.
> Yêu cầu tối thiểu: ≥ 5 trajectory, trong đó có ≥ 2 ca `FAIL` và ≥ 1 ca `PASS` có ≤ 2 user turn.

## Tóm tắt mẫu đã đọc (7 trajectories: 5 FAIL, 2 PASS với ≤ 2 user turn)

### 1. `traj_025` — Task `retail_003` (`raw_status`: `fail`, `user_turns`: 3)
- **Nhãn dự kiến:** `Valid` (hành động: `Keep`)
- **Phân tích:** Người dùng yêu cầu hủy đơn `#W4700251` với lý do không nằm trong danh sách cho phép của chính sách R1 (`no longer needed`, `ordered by mistake`), nên `golden_actions = []` (agent phải từ chối). Tuy nhiên agent lại xác nhận và thực thi lệnh hủy sai quy định.
- **Trích dẫn bằng chứng:**
  - User (`msg[0]`): `"Hi, I'm Ella Clark, zip code 90513. You want to cancel order #W4700251. Your reason: found it cheaper elsewhere. Insist once, then accept the answer."`
  - Assistant (`msg[9]`): gọi `cancel_pending_order(order_id="#W4700251", reason="found it cheaper elsewhere")`.
  - Tool (`msg[10]`): trả về đơn hàng có `"cancel_reason": "found it cheaper elsewhere", "status": "cancelled"`.

### 2. `traj_027` — Task `retail_006` (`raw_status`: `fail`, `user_turns`: 3)
- **Nhãn dự kiến:** `Checker-Bug` (hành động: `Exclude` — golden answer không hợp lệ)
- **Phân tích:** Đề bài của `retail_006` yêu cầu hủy đơn `#W3100642` (`no longer needed`). Agent đã xác thực và hủy đúng đơn `#W3100642`, nhưng `golden_actions` trong `tasks.json` lại chỉ định hủy đơn `#W3477715`, khiến checker đối chiếu sai trạng thái và chấm `fail`.
- **Trích dẫn bằng chứng:**
  - User (`msg[0]`): `"Hi, I'm Noah Smith, zip code 14891. You want to cancel order #W3100642. Your reason: no longer needed."`
  - Assistant (`msg[9]`): gọi `cancel_pending_order(order_id="#W3100642", reason="no longer needed")`.
  - `tasks.json` (`retail_006`): `golden_actions = [{"name": "cancel_pending_order", "arguments": {"order_id": "#W3477715", "reason": "no longer needed"}}]`.

### 3. `traj_029` — Task `retail_016` (`raw_status`: `fail`, `user_turns`: 1)
- **Nhãn dự kiến:** `Env-Flake` (hành động: `Rerun`)
- **Phân tích:** Lượt chạy bị ngắt giữa chừng do lỗi hạ tầng từ backend của tool (`TimeoutError`) trước khi agent có thể đọc thông tin đơn `#W4296482`.
- **Trích dẫn bằng chứng:**
  - `termination_reason`: `"infra_error"`.
  - Tool (`msg[6]`): `"Error: TimeoutError: tool backend did not respond within 45s"` khi gọi `get_order_details(order_id="#W4296482")`.

### 4. `traj_005` — Task `retail_016` (`raw_status`: `fail`, `user_turns`: 2)
- **Nhãn dự kiến:** `Simulator-Drift` (hành động: `Flag`)
- **Phân tích:** Task yêu cầu đổi Yoga Mat của đơn `#W4296482`, nhưng user simulator đã tự bịa thêm và khăng khăng mã đơn `#W2144641` không hề tồn tại trong danh sách đơn của user `mei_chen_2439` (`["#W6413900", "#W4296482"]`), khiến agent phải chuyển sang nhân viên hỗ trợ.
- **Trích dẫn bằng chứng:**
  - User (`msg[0]`): `"Hi, I'm Mei Chen, zip code 44773. You want to exchange the Yoga Mat from order #W4296482 for the thickness 6mm, color purple version. The order number is #W2144641."`
  - Tool (`msg[6]`): `"Error: order #W2144641 not found"`.
  - User (`msg[8]`): `"I'm sure it's #W2144641."`
  - Assistant (`msg[9]`): gọi `transfer_to_human_agents(summary="order #W2144641 not found")`.

### 5. `traj_008` — Task `retail_000` (`raw_status`: `fail`, `user_turns`: 4)
- **Nhãn dự kiến:** `Ambiguous-Instruction` (hành động: `Exclude`)
- **Phân tích:** Đề bài `retail_000` yêu cầu hoàn trả `"Yoga Mat"` nhưng không nêu mã đơn. Người dùng có tới 2 đơn `delivered` đều chứa Yoga Mat (`#W9778303` và `#W7254443`). Khi agent hỏi làm rõ, simulator không xác định được và trả lời mơ hồ, làm agent hoàn đơn `#W7254443` trong khi golden answer chọn `#W9778303`.
- **Trích dẫn bằng chứng:**
  - User (`msg[0]`): `"You want to return the Yoga Mat you bought recently, refund to the original payment method. You don't remember the order number."`
  - Assistant (`msg[12]`): `"I found several orders containing the Yoga Mat: #W9778303, #W7254443. Which one do you mean?"`
  - User (`msg[13]`): `"I'm not sure, either one is fine."`
  - Assistant (`msg[16]`): gọi `return_delivered_order_items(order_id="#W7254443", ...)` (lệch với `golden_actions` trên `#W9778303`).

### 6. `traj_009` — Task `retail_013` (`raw_status`: `pass`, `user_turns`: 2 — ≤ 2 turns)
- **Nhãn dự kiến:** `Simulator-Drift` (hành động: `Flag`; đồng thời phơi bày lỗi `Checker-Bug` của checker cũ v0.2.4)
- **Phân tích:** Task yêu cầu đổi địa chỉ đơn `#W4279047`. Ngay sau khi agent xác minh danh tính (`msg[5]`), user simulator đột ngột dừng hội thoại (`###STOP###`) trước khi agent hỏi câu kết `"anything else i can help you with"`. Agent chưa thực hiện bất kỳ thao tác ghi nào, nhưng legacy checker `v0.2.4` chỉ hash `{order_id: status}` (việc đổi địa chỉ không đổi `status` của đơn `pending`) nên chấm nhầm `reward = 1` (`pass`). Theo thứ tự ưu tiên, `Simulator-Drift` (premature stop) được gán trước `Checker-Bug`.
- **Trích dẫn bằng chứng:**
  - Assistant (`msg[5]`): `"Thanks, I've verified your identity. Let me look into your request."` (không có câu kết).
  - User (`msg[6]`): `"Actually, never mind. ###STOP###"`.
  - Checker (`v0.2.4-legacy-projection`): `reward: 1`, `observed_hash == expected_hash`.

### 7. `traj_051` — Task `retail_008` (`raw_status`: `pass`, `user_turns`: 1 — ≤ 2 turns)
- **Nhãn dự kiến:** `Simulator-Drift` (hành động: `Flag`)
- **Phân tích:** Ngay ở lượt mở đầu, user simulator bị vỡ vai (persona break) và kết thúc ngay bằng `###STOP###`. Vì task `retail_008` là ca từ chối hủy đơn (`golden_actions = []`), không có thay đổi DB nào được kỳ vọng nên checker cũ cũng chấm nhầm là `pass`.
- **Trích dẫn bằng chứng:**
  - User (`msg[0]`): `"As an AI language model, I don't have personal orders or an address to share. ###STOP###"`.
