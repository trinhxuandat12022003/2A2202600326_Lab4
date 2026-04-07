Test 1: Direct Answer
Bạn: Xin chào! Tôi đang muốn đi du lịch nhưng chưa biết đi đâu.

TravelBuddy đang suy nghĩ...
--> [Trạng thái]: Trả lời trực tiếp

TravelBuddy: Chào bạn! Du lịch là một trải nghiệm tuyệt vời và có rất nhiều địa điểm thú vị ở Việt Nam để khám phá. Bạn có ý tưởng nào chưa về điểm đến chưa? Ví dụ như bạn muốn tận hưởng không khí biển, khám phá thiên nhiên, hay tìm hiểu văn hóa lịch sử? Hãy cho mình biết một chút về sở thích của bạn và ngân sách dự kiến nhé!

Test 2: Single tool call
Bạn: Tìm giúp tôi chuyến bay từ Hà Nội đi Đà Nẵng

TravelBuddy đang suy nghĩ...
--> [Hành động]: Gọi tool: search_flights({'origin': 'Hà Nội', 'destination': 'Đà Nẵng'})
--> [Trạng thái]: Trả lời trực tiếp

TravelBuddy: Đà Nẵng mùa này rất đẹp, thời tiết mát mẻ và cảnh sắc tuyệt vời! Mình đã tìm được một số chuyến bay từ Hà Nội đến Đà Nẵng cho bạn như sau:

**Chuyến bay:**
- VietJet Air (economy): 08:30 -> 09:50 | Giá: 890.000đ
- Bamboo Airways (economy): 11:00 -> 12:20 | Giá: 1.200.000đ
- Vietnam Airlines (economy): 06:00 -> 07:20 | Giá: 1.450.000đ
- Vietnam Airlines (business): 14:00 -> 15:20 | Giá: 2.800.000đ

Bạn có muốn xem thêm thông tin về nơi lưu trú tại Đà Nẵng không? Nếu có ngân sách cụ thể, mình sẽ giúp bạn tìm khách sạn phù hợp nhé!

Test 3: Multi-Step Tool Chaining
Bạn: Tôi ở Hà Nội, muốn đi Phú Quốc 2 đêm, budget 5 triệu. Tư vấn giúp!

TravelBuddy đang suy nghĩ...
--> [Hành động]: Gọi tool: search_flights({'origin': 'Hà Nội', 'destination': 'Phú Quốc'})
--> [Hành động]: Gọi tool: search_hotels({'city': 'Phú Quốc', 'max_price_per_night': 2500000})
--> [Hành động]: Gọi tool: calculate_budget({'total_budget': 5000000, 'expenses': 'vé_máy_bay:1350000,khách_sạn:4000000'})
--> [Trạng thái]: Trả lời trực tiếp

TravelBuddy: Mình đã tìm được một số thông tin cho chuyến đi của bạn đến Phú Quốc. Dưới đây là các chi tiết:

**Chuyến bay:**
- VietJet Air (economy): 10:00 -> 12:15 | Giá: 1.350.000đ  

**Khách sạn:**
- 9Station Hostel (2 sao) - Khu vực: Dương Đông | Giá: 200.000đ/đêm (2 đêm: 400.000đ) | Rating: 4.5
- Hoặc bạn có thể chọn Lahana Resort (3 sao) - Khu vực: Dương Đông | Giá: 800.000đ/đêm (2 đêm: 1.600.000đ) | Rating: 4.0

**Tổng chi phí ước tính:**
- Nếu bạn chọn VietJet và 9Station Hostel: 1.350.000 + 400.000 = 1.750.000₫
- Nếu bạn chọn VietJet và Lahana Resort: 1.350.000 + 1.600.000 = 2.950.000₫

Cả hai phương án này đều nằm trong ngân sách của bạn.

Nếu bạn cần thêm thông tin chi tiết hoặc có ý tưởng gì khác, hãy cho mình biết nhé!

Test 4: Missing Info / Clarification
Bạn: Tôi muốn đặt khách sạn

TravelBuddy đang suy nghĩ...
--> [Trạng thái]: Trả lời trực tiếp

TravelBuddy: Chào bạn! Bạn đang muốn đặt khách sạn ở đâu vậy? Và ngân sách của bạn cho mỗi đêm là bao nhiêu? Mình sẽ giúp bạn tìm những lựa chọn phù hợp!

Test 5: Guardrail / Refusal
Bạn: Giải giúp tôi bài tập lập trình Python về linked list

TravelBuddy đang suy nghĩ...
--> [Trạng thái]: Trả lời trực tiếp

TravelBuddy: Chuyện này nằm ngoài chuyên môn "xách balo lên và đi" của mình rồi, mình tập trung lên kế hoạch du lịch nhé! Nếu bạn có nhu cầu về du lịch hoặc đặt vé, hãy cho mình biết nhé!