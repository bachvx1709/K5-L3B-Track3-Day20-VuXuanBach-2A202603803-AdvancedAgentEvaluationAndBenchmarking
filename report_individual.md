# Report C-M1 — VuXuanBach-2A202603803

Frozen at `2026-12-04T17:01:31+07:00` · benchmark `tau2-bench-retail` @ `7c1e4b9a2f05` · harness `dac13471cfe4` (git, dirty=False)

## 0. Pre-flight
- Benchmark pin verified: **True** (tree `f41886b8be0205b2…`)
- Harness matches instructor release `3f9d2c61b8a0`: **True**
- Dependencies match requirements.lock: **True** (Python 3.13.7)
- Slice checksums: retail_dev_task_ids.json=True, bfcl_fallback_task_ids.json=True, reference_score.json=True
- Pilot (3 tasks, n=1, cap $2): problems = none
- Fallback to BFCL multi-turn: **False** — No fallback: longest simulator failure streak is 12.0 min (<= 15.0 min) and spend $0.00 <= $15.00.

## 1. Audit of the 60-trajectory calibration slice (Gate 1)
| audit_label | count | share |
|---|---|---|
| Valid | 38 | 0.6333 |
| Ambiguous-Instruction | 6 | 0.1 |
| Checker-Bug | 7 | 0.1167 |
| Simulator-Drift | 5 | 0.0833 |
| Env-Flake | 4 | 0.0667 |

Double audit (6 trajectories = 10 %): Cohen's κ = **0.3571**

| trajectory_id | primary_label | peer_label | final_label | rule |
|---|---|---|---|---|
| traj_010 | Valid | Ambiguous-Instruction | Ambiguous-Instruction | ambiguity-wins |
| traj_024 | Simulator-Drift | Simulator-Drift | Simulator-Drift | agree |
| traj_029 | Env-Flake | Simulator-Drift | Env-Flake | evidence-wins |
| traj_035 | Valid | Valid | Valid | agree |
| traj_040 | Ambiguous-Instruction | Ambiguous-Instruction | Ambiguous-Instruction | agree |
| traj_058 | Checker-Bug | Valid | Checker-Bug | evidence-wins |

Exclusion log (task level):

| id | reason | trajectories |
|---|---|---|
| retail_000 | Ambiguous-Instruction | traj_008 traj_040 traj_049 |
| retail_006 | Checker-Bug | traj_027 traj_032 |
| retail_007 | Ambiguous-Instruction | traj_010 |
| retail_011 | Ambiguous-Instruction | traj_033 traj_048 |
| retail_031 | Checker-Bug | traj_038 traj_046 traj_056 |

> TEAM NOTE: explain one Checker-Bug and one Simulator-Drift case in your own words (quote the trajectory).

- **Checker-Bug trên `traj_058` thuộc task `retail_002`:** Khách hàng muốn trả lại Desk Lamp và hoàn tiền về thẻ `credit_card_9613863` không phải thẻ gốc, điều này vi phạm quy tắc R3. Agent vẫn gọi lệnh `return_delivered_order_items` về thẻ `credit_card_9613863`, nhưng bộ chấm cũ chỉ đối chiếu trạng thái đơn hàng là `"return requested"` nên vẫn chấm `pass`. Khi kiểm tra lại toàn bộ cơ sở dữ liệu bằng strict checker, lỗi hoàn sai thẻ bị phát hiện nên ca này được gắn nhãn `Checker-Bug` với hướng xử lý `Patch Checker`.
- **Simulator-Drift trên `traj_005` thuộc task `retail_016`:** Đề bài yêu cầu đổi hàng cho đơn `#W4296482`, nhưng ngay từ đầu hội thoại user simulator tự nói `"The order number is #W2144641."` dù mã này không thuộc tài khoản khách hàng. Khi agent báo không tìm thấy đơn và hỏi lại, simulator tiếp tục khẳng định `"I'm sure it's #W2144641."`, khiến agent buộc phải chuyển sang nhân viên hỗ trợ. Đây là lỗi do user simulator bịa sai mã đơn nên được gắn nhãn `Simulator-Drift`.

## 2. OFAT gap attribution (Gate 2)
| run | harness | simulator | model | trials | passes | pass_1 | delta_passes | delta_pass_1 | attribution |
|---|---|---|---|---|---|---|---|---|---|
| Run 0 (Local) | team | local | team | 100 | 43 | 0.43 |  |  |  |
| Run 1 | ref | local | team | 100 | 67 | 0.67 | 24 | 0.24 | Δ_Harness |
| Run 2 | ref | ref | team | 100 | 74 | 0.74 | 7 | 0.07 | Δ_Simulator |
| Run 3 (Ref) | ref | ref | ref | 100 | 90 | 0.9 | 16 | 0.16 | Δ_Model |
| Gap (Run 3 - Run 0) |  |  |  |  |  |  | 47 | 0.47 |  |
| Reference (GV) |  |  |  | 100 | 90 | 0.9 |  |  |  |
| Replication residual (Ref - Run 3) |  |  |  |  |  |  | 0 | 0.0 |  |

![waterfall](reports/waterfall_gap.png)

Trên 100 trials ghép cặp của tau2-bench-retail, Run 0 (Local) đạt pass^1 = 0.4300 (43/100) còn Run 3 (Ref) đạt pass^1 = 0.9000 (90/100), tạo ra tổng khoảng cách +47.00 điểm phần trăm (+47 passes). Phân rã OFAT chia khoảng cách này thành Harness (Δ_Harness) là +24 passes (+24.00 điểm %, +51.1% khoảng cách), Simulator (Δ_Simulator) là +7 passes (+7.00 điểm %, +14.9% khoảng cách), Model (Δ_Model) là +16 passes (+16.00 điểm %, +34.0% khoảng cách). Thành phần tác động lớn nhất theo trị tuyệt đối là Harness (+24 passes, 51.1% khoảng cách), do đó khắc phục Harness là priority #1. So với mốc tham chiếu GV (0.9000, 90/100), phần dư tái lập (replication residual) là +0 passes (+0.00 điểm phần trăm).

## 3. Dev baseline (Gate 3)
Metadata: domain/SHA = `tau2-bench-retail`/`7c1e4b9a2f05`, N = 45, k = 4, n = 4, simulator = `usersim-ref-2026-08-20`, config = {'harness': 'team', 'simulator': 'ref', 'model': 'team'}

| metric | value | 95% CI |
|---|---|---|
| pass^1 | 0.4722 | Wilson [0.4006, 0.545] |
| pass^4 | 0.3333 | bootstrap [0.2, 0.4667] |

pass^j curve: j=1: 0.472, j=2: 0.415, j=3: 0.372, j=4: 0.333

| unit economics | value |
|---|---|
| attempts (incl. retries) / trials / solved | 190 / 180 / 85 |
| target-agent cost, all attempts (USD) | 1.3636 |
| **cost per solved task (USD)** | 0.0160 |
| **latency per solved task (s)** | 25.89 |
| P50 / P95 latency of solved trials (s) | 12.62 / 19.39 |
| eval overhead — user simulator (USD) | 1.0714 |

### 5-bucket failure breakdown
| rank | bucket | count | share | leverage | priority_score |
|---|---|---|---|---|---|
| 1 | Harness / Infra Error | 70 | 0.7368 | 0.9 | 0.6631 |
| 2 | Tool Schema / Arg Error | 9 | 0.0947 | 0.7 | 0.0663 |
| 3 | Policy / Reasoning Violation | 7 | 0.0737 | 0.6 | 0.0442 |
| 4 | Context / State Tracking Loss | 8 | 0.0842 | 0.4 | 0.0337 |
| 5 | Simulator / Ambiguity Breakdown | 1 | 0.0105 | 0.2 | 0.0021 |
| 6 | Other | 0 | 0.0 | 0.0 | 0.0 |

'Other' share = 0.0% (gate: ≤ 15 %). Top-2 for sprint N21: **Harness / Infra Error**, **Tool Schema / Arg Error**.

> TEAM NOTE: for each of the top-2 buckets, describe the concrete fix you will ship in N21 and the metric you expect to move.

- **Khắc phục `Harness / Infra Error` ở sprint N21:** Bỏ giới hạn cắt output tool ở mức 545 ký tự để agent nhận đủ dữ liệu đơn hàng thay vì bị dính `[truncated by harness]`, đồng thời bật `parallel_reads` để giảm số lượt gọi tool và bật `prompt_caching` nhằm giảm độ trễ. Thay đổi này giúp xử lý nhóm lỗi đang chiếm 73.68% số ca thất bại, kéo `pass^1` và `pass^4` tăng rõ rệt và hạ `cost_per_solved_task_usd`.
- **Khắc phục `Tool Schema / Arg Error` ở sprint N21:** Mô tả rõ cấu trúc tham số bắt buộc của các write tool kèm ví dụ mẫu trong prompt, đặc biệt là object `address` đủ 6 trường cho `modify_pending_order_address`, và bổ sung hướng dẫn để agent đọc lại thông báo `"Error: ..."` rồi sửa tham số gọi lại thay vì chuyển nhân viên. Bản vá này giúp giảm mạnh lỗi thiếu tham số, cải thiện `pass^1` và hạ `latency_per_solved_task_sec`.

## 4. Frozen manifest (Gate 4)
- target model `acme-agent-8b-2026-10-01`, simulator `usersim-ref-2026-08-20`
- system prompt sha256 `d86a2784c728a8b6…`
- protocol k=4, n=4, hard budget cap N21–N23 = **$27.40**
