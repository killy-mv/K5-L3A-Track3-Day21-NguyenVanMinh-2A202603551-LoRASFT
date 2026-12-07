# Mask audit · A-0002 · decision 3/4

Người dùng: Lo lx-0260 bi tre, doi sang xe khac phu hop giup toi.

## Phần được tính loss (37 / 1194 token)

```text
<tool_call>
{"name": "assign_vehicle", "arguments": {"shipment_id": "LX-0260", "vehicle_id": "XL-89"}}
</tool_call><|im_end|>
```

## Phần bị loại khỏi loss (trích)

```text
"customer_id": "C-002", "origin_hub": "CT1", "dest_city": "Cần Thơ", "status": "in_transit", "cold_chain": 0, "weight_kg": 1800, "promised_date": "2027-03-13", "vehicle_id": "XL-90"}
</tool_response><|im_end|>
<|im_start|>assistant
<tool_call>
{"name": "find_vehicles", "arguments": {"hub": "CT1", "vehicle_type": "truck", "min_capacity_kg": 1800}}
</tool_call><|im_end|>
<|im_start|>user
<tool_response>
[{"vehicle_id": "XL-89", "type": "truck", "capacity_kg": 3000}, {"vehicle_id": "XL-87", "type": "truck", "capacity_kg": 5000}]
</tool_response><|im_end|>
<|im_start|>assistant
<think>

</think>


```

| Kiểm tra | Kết quả |
|---|---|
| Tool result có bị tính loss không | False |
| Prompt lúc inference là prefix của text training | True |
| Số token supervised theo mode | {'decision': 37, 'all-assistant': 106, 'everything': 1194} |
| Render cả trajectory: số lượt có prefix đúng | 1/4 |

## Nhận xét của bạn

Ở chế độ decision, loss chỉ áp dụng lên quyết định cuối của model trong sample này: lời gọi assign_vehicle và token kết thúc; system prompt, yêu cầu người dùng, schema tool và kết quả tool đều là context. Chỉ 37/1.194 token (3,1%) được tính loss, còn tool result bị loại vì đó là observation do môi trường trả về chứ không phải nội dung model tạo ra; học trên phần này có thể khiến model bắt chước hoặc tự tạo ra kết quả tool thay vì học cách gọi tool. Chế độ all-assistant tính 106 token do bao gồm thêm các lượt assistant trước đó, còn everything tính cả 1.194 token, kể cả prompt và tool result, nên không phù hợp với mục tiêu chỉ học quyết định cần sinh. Kiểm tra prefix đúng với sample của quyết định cuối, nhưng khi render toàn trajectory chỉ có 1/4 lượt khớp; vì vậy dữ liệu cần được tách thành một row cho mỗi quyết định để prompt lúc train khớp với prompt lúc inference.
