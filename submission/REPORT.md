# LAB 21 · Báo cáo (1 trang)

Nhóm: Nguyễn Ngọc Ninh (cá nhân, 2A202603774) · Máy: laptop Windows, NVIDIA RTX 3050 Laptop 4 GB (bf16) · Adapter: live, tự train
Đường: LogiX · Model: Qwen/Qwen3-0.6B
Repo: K5-L34B-Track3-Day21-NguyenNgocNinh-2A202603774-LoRA-SFT-Lab-Student · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: chưa upload; adapter `n21-lora` hiện chỉ có trên máy local, GGUF đã export nhưng chưa upload (xem §4) · Công cụ AI đã dùng: Claude Code (sửa lỗi Windows, viết báo cáo)

## 1 · Mask audit
Ở mode `decision`, chỉ 37/1194 token (3.1%) mang loss: đúng một khối `<tool_call>…</tool_call><|im_end|>` là quyết định cuối của dòng.
System prompt, schema tool, câu user, các lượt gọi tool trước và mọi `<tool_response>` đều là context (label -100). Tool result bị loại
vì đó là lời của môi trường (SQLite), train lên nó sẽ dạy model tự bịa observation. Prompt lúc inference là prefix của text lúc train (True).

## 2 · Train
Config: r=16, α=32, dropout 0.05, target all-linear, lr 2e-4, 1 epoch, batch hiệu dụng 8 (1 × grad-accum 8), max_length 1536, seed 21 ·
rows: 1040 (1058 trajectory đọc → 782 qua verdict → 727 sau khử trùng → 1040 dòng quyết định; 34 400 token supervised = 3.08%) ·
tham số train: 10.09M / 606M · 130 step · thời gian: 20.5 phút (1232 s). Split theo `task_id`, task dev không vào train (script assert).
Loss giảm từ 0.68 (step 5) xuống ~0.002–0.006 sau step 60: chỉ nói model chép được đúng định dạng/quyết định trên dòng train,
không nói nó làm đúng task trên dev, nên không dùng loss để chọn adapter; câu trả lời nằm ở §3.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3)

20 task dev contract A (A-0019 … A-0087) và 20 task contract B (B-0005 … B-0158), cùng ID cho base và adapted, temperature 0.7, tất cả nhãn `live`.

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few (base zero = 0.15) | 0.40 | 9895 |
| adapted | zero | 0.95 | 3039 |
| regression: contract còn lại (SQL, few-shot) | base → adapted | 0.20 → 0.40 | 1778 → 1094 |

Kết luận: trên contract A (tool-call), adapter zero-shot thắng prompt mạnh nhất của base (few-shot): pass^3 0.40 → 0.95,
token / task giải được giảm ~3.3 lần (9895 → 3039) vì prompt ngắn hơn (1034 vs 1918 token/call) và ít lượt hỏng.
Không thấy regression trên SQL: pass^3 tăng 0.20 → 0.40, chủ yếu do format (0.62 → 1.00), tức adapter giúp model chỉ trả một khối
```` ```sql ```` thay vì kèm suy luận thừa; độ chính xác kết quả vẫn thấp (pass^1 0.47). Với 20 task, chênh lệch SQL nằm trong vùng nhiễu, không kết luận adapter "giỏi SQL hơn".

## 4 · Export
Chạy lại 10 task dev đầu (A-0019 … A-0058), k = 3, prompt zero, qua `llama-server --jinja` (CPU), có gửi `enable_thinking=false`.

| file | MB | pass^k |
|---|---|---|
| trước export (HF, cùng 10 task) | — | 0.90 |
| n21-f16.gguf | 1198.2 | 0.00 |
| n21-Q4_K_M.gguf | 396.7 | 0.00 |

Export làm mất toàn bộ điểm: cả f16 và Q4_K_M đều 0/10 dù format = 1.00. Template có nằm trong GGUF (`template_in_gguf: true`).
Vì f16 (chưa quantize) cũng về 0, lỗi không phải do quantize. Mọi lượt chỉ có 1 turn: model trả lời luôn, không gọi `get_shipment`/`assign_vehicle`
(lỗi phổ biến: "trả lời trạng thái mà không gọi get_shipment", "số xe bị đổi trạng thái = 0"). Prompt/call qua server là 919 token so với 1034 ở HF,
nên nghi chat template của GGUF render tool schema khác lúc train (đúng điều README cảnh báo: GGUF là một model mới cho tới khi dev slice nói khác).
Chưa kịp tìm nguyên nhân gốc trước hạn; chưa thử `--no-template-kwargs`, chưa chạy Q8_0. Adapter/GGUF chưa upload link.

## 5 · Điều chúng tôi chưa chắc
- Chỉ 20 task dev mỗi contract (`--limit 20` do máy 4 GB chậm), k = 3, một seed train, temperature 0.7: khoảng tin cậy rộng, nhất là regression SQL (±1–2 task đổi số đáng kể).
- Base chỉ thử `zero` và `few` (4 ví dụ), chưa thử many-shot; baseline mạnh nhất có thể cao hơn 0.40.
- Một cấu hình train duy nhất, không sweep; không có bonus.
- Round-trip GGUF chỉ trên 10 task, k = 3; điểm 0.00 chưa được chẩn đoán (template/tool schema qua llama-server); adapter/GGUF chưa có link công khai.
