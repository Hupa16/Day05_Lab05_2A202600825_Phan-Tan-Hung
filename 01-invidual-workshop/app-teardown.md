# Workshop — Mổ App AI Thật

**Thời gian:** 35-45 phút  
**Hình thức:** cá nhân trước, chia sẻ theo nhóm sau  
**Output:** finding note + sketch `as-is / to-be`

Mục tiêu không phải chấm "UI đẹp hay xấu". Mục tiêu là dùng sản phẩm thật như một bài needfinding: tìm chỗ product gãy trong workflow thật, rồi viết finding đó thành quyết định product.

## 1. Chọn một sản phẩm để dùng thử

| Sản phẩm | AI feature | Cách truy cập |
|---|---|---|
| **V-App — V-AI** | Trợ lý voice/text, gợi ý theo ngữ cảnh | App V-App |

## 2. Dùng thử: promise vs reality

Ghi nhanh:

- **Product hứa gì?** Trợ lý ảo tìm kiếm thông tin địa điểm, dịch vụ, gợi ý ăn uống theo ngữ cảnh xung quanh khu vực.
- **User nào được hứa sẽ được giúp?** Cư dân, sinh viên, khách tham quan khu vực Vinhomes Ocean Park / VinUni muốn tìm nhanh quán ăn, thông tin địa phương.
- **Bạn kỳ vọng AI làm được task nào?**
  1. Tìm quán ăn chung chung quanh vị trí hiện tại.
  2. Gợi ý quán ăn theo ngân sách cực kỳ cụ thể và ngặt nghèo (ví dụ 15k).
  3. Cung cấp thông tin chi tiết/chuyên sâu khi được hỏi (thông tin chủ quán).
- **Khi dùng thật, điểm gãy xuất hiện ở đâu?**
  - Khi user có ngân sách rất thấp (15k) và đòi ăn "cơm ngon", AI nhận diện đúng là không có quán cơm 15k, nhưng lại đi gợi ý quán cơm 30k-45k (vượt quá ngân sách user). AI không giải quyết được core intent là "tôi chỉ có 15k trong túi".

Evidence cần có:

- **Screenshot:** Tham khảo 5 ảnh đính kèm (hỏi quán ăn, hỏi cơm 15k, hỏi thông tin chủ quán).
- **Prompt đã thử:**
  - "Tìm cho tôi quán ăn xung quanh"
  - "Túi tôi đang có 15k chọn cho tôi quán cơm ngon"
  - "Cho tôi thông tin về chủ quán cơm xuân phong"
- **Hành vi quan sát được:**
  - Nhận diện tốt vị trí hiện tại (VinUni) và đưa ra danh sách rất chi tiết, có phân loại (trong mall, lân cận, loại món ăn).
  - Khi hỏi mức giá 15k, AI so sánh với mặt bằng chung và gợi ý các quán giá gần nhất (30k-45k).
  - Khi hỏi thông tin không public (chủ quán), AI trả lời an toàn là không có dữ liệu cụ thể.

## 3. Vẽ 4 paths

| Path | Câu hỏi cần trả lời |
|---|---|
| Happy | **Khi AI đúng và tự tin, user thấy gì?** Thấy danh sách quán ăn được phân loại rõ ràng, trích xuất từ nhiều nguồn (mytour, eva), đúng vị trí (VinUni/Ocean Park). |
| Low-confidence | **Khi AI không chắc, hệ thống có hỏi lại, show options không?** Khi hỏi quán cơm 15k, AI xác nhận không có và đưa ra options giá gần nhất (quán 25-35k), đồng thời giải thích mặt bằng giá khu vực. |
| Failure | **Khi AI sai, user biết bằng cách nào và sửa thế nào?** AI "fail" ở việc giải quyết intent: túi user **chỉ có 15k** nhưng AI vẫn gợi ý quán 30-45k. User không thể áp dụng kết quả này mà phải tự đổi prompt (vd: "vậy 15k mua được gì?"). |
| Correction | **Khi user sửa, correction có lưu/log không?** Chưa có biểu hiện cho thấy AI tự học lại flow này, user phải tự chủ động đổi câu hỏi sang món ăn khác rẻ hơn. |

## 4. Viết finding thành quyết định

```text
Khi user yêu cầu "Túi tôi đang có 15k chọn cho tôi quán cơm ngon",
AI không tìm được quán cơm 15k nên đã chuyển sang gợi ý quán cơm có giá 30k-45k,
hậu quả là giải pháp đưa ra không khả thi vì user không đủ tiền để ăn ở đó.
Lỗi thuộc layer Intent (AI bám vào entity "quán cơm" thay vì giải quyết intent "ăn no với ngân sách 15k").
Nên sửa bằng UX recovery / Fallback: Khi không thỏa mãn được ngân sách cho một loại món ăn cụ thể, AI nên chủ động gợi ý đổi món. (Ví dụ: "Khu vực này quán cơm từ 25k, nhưng với 15k bạn có thể mua Bánh mì/Xôi ở [Địa điểm]").
```

## 5. Sketch as-is / to-be

- **As-is:** flow hiện tại, đánh dấu điểm gãy.
  - User: "Túi tôi có 15k, chọn quán cơm ngon"
  - AI: "Khu vực này cơm rẻ nhất là 25-35k. Gợi ý: Quán Xuân Phong 30k-45k, Bếp 2 Cô Tấm 35k-55k." -> **[ĐIỂM GÃY: User không đủ tiền mua, bot đưa ra lựa chọn vô dụng]**

- **To-be:** flow đề xuất, đánh dấu path đã sửa.
  - User: "Túi tôi có 15k, chọn quán cơm ngon"
  - AI: "Khu vực này quán cơm bình dân từ 25k nên 15k chưa đủ."
  - AI: **"Tuy nhiên, với 15k bạn có thể ăn no bằng Bánh mì, Xôi, hoặc Bún tại các điểm sau..."** -> **[PATH ĐÃ SỬA: Pivot sang options khác vừa với ngân sách]**

## 6. Tự kiểm trước khi nộp

- [x] Có ít nhất 1 screenshot hoặc observation cụ thể.
- [x] Có đủ 4 paths hoặc nói rõ path nào chưa có trong product.
- [x] Finding được viết thành product decision, không chỉ là nhận xét.
- [x] Sketch có as-is và to-be.
- [x] Có một câu nói rõ finding này sẽ đổi gì trong SPEC.
