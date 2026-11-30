# Lab Ngày 16 · Teardown sản phẩm AI

- **Sản phẩm:** Trình duyệt Cốc Cốc trên máy tính, trọng tâm là **Hỏi AI**.
- **Học viên:** Nguyễn Xuân Hùng
- **Mã học viên:** 2A202603599
- **Ngày chốt nguồn:** 30/11/2026
- **Lý do chọn:** Cốc Cốc đặt AI ngay vào lúc người dùng đọc web hoặc xem YouTube. Google vừa cung cấp một công cụ AI mà Cốc Cốc tích hợp, vừa đưa Gemini vào Chrome tại Việt Nam. Trường hợp này cho phép đánh giá lợi thế của nhà phân phối khi chính nhà cung cấp model cạnh tranh ở lớp trình duyệt. [Cốc Cốc – Hỏi AI][hoi] · [Google – Gemini trong Chrome][apac]

**Phạm vi.** Bài tập trung vào Hỏi AI trên desktop. AI Chat đời trước và AI Search chỉ xuất hiện trong timeline để giải thích bối cảnh. Số 30 triệu+ là quy mô người dùng trình duyệt do Cốc Cốc công bố. Nguồn đã đọc chưa có số người dùng riêng của Hỏi AI. [Tài liệu giới thiệu Cốc Cốc][scale]

## §1 Timeline

| Thời điểm | Nước đi | Bối cảnh lúc đó | Vì sao là nước đi lớn | Link |
| --- | --- | --- | --- | --- |
| 29/05/2023 | Giới thiệu Cốc Cốc AI Chat và AI Search. | Cốc Cốc thành lập AI Lab để đưa AI vào trình duyệt và công cụ tìm kiếm. AI Chat đời này dựa trên GPT-3.5 và dữ liệu tìm kiếm Cốc Cốc, theo công bố của hãng. | Cốc Cốc thử hai cách đưa AI đến người dùng: giao diện hội thoại và câu trả lời ngay trên trang kết quả. | [Công bố ra mắt][launch] · [Thông tin GPT-3.5][oldmodel] |
| 01/08/2025 | Dừng AI Chat đời trước. | Cốc Cốc nói sẽ tập trung phát triển giải pháp AI mới, đồng thời duy trì Hộp trả lời AI và Cốc Cốc Học Tập. | Đóng một điểm vào AI là quyết định phân phối sản phẩm. Lý do thương mại, số người dùng rời đi và quan hệ nhân quả với Hỏi AI chưa được công bố trong nguồn này. | [Thông báo ngừng hoạt động][sunset] |
| 09/04/2026 | Công bố Hỏi AI trên desktop, mở từ thanh địa chỉ hoặc menu chuột phải. | Cách dùng chatbot riêng thường đòi hỏi chép nội dung và chuyển tab, theo tình huống Cốc Cốc mô tả. | Đưa lệnh tóm tắt, giải thích và viết lại đến ngay tài liệu đang đọc. Trang gốc và câu trả lời có thể ở cạnh nhau. | [Công bố Hỏi AI][web] |
| 07/07/2026 | Mở rộng Hỏi AI sang tóm tắt và hỏi đáp YouTube. | Google đã công bố triển khai Gemini trong Chrome tại một số thị trường gồm Việt Nam ngày 20/04/2026, với khả năng hỏi về video YouTube. | Hỏi AI chuyển từ hỗ trợ đọc web sang hỗ trợ chọn phần video cần xem, trong khi đối thủ đã tham gia cùng quy trình. | [Cập nhật YouTube][video] · [Công bố của Google][apac] |
| 04/08/2026 | Thêm dịch phụ đề YouTube, toàn trang và đoạn được chọn vào Hỏi AI. | Hỏi AI đã xử lý nội dung trang và video. Đợt cập nhật đặt thao tác dịch ở cùng điểm vào. | Người học có thể tóm tắt rồi dịch phần liên quan ngay khi gặp rào cản ngôn ngữ. | [Cập nhật Dịch][translate] |

## §2 JTBD và bốn lực

**Nhóm giả định:** Sinh viên Việt Nam dùng máy tính để đọc tài liệu tiếng Anh và xem video hướng dẫn phục vụ bài học hoặc dự án.

**JTBD chính.** “Khi đang đọc tài liệu tiếng Anh dài hoặc xem video hướng dẫn để làm bài, tôi muốn hiểu nhanh các ý chính, tra rõ đoạn khó và quay lại đúng phần liên quan, để quyết định cần xem kỹ chỗ nào và tiếp tục làm bài.”

**Cách cũ.** Đọc lướt hoặc tua theo chương. Khi gặp đoạn khó, chép văn bản hoặc phụ đề sang công cụ dịch hay chatbot, rồi quay lại tab gốc để đối chiếu. Đây là giả định về hành vi của nhóm đã chọn, dựa trên tình huống Cốc Cốc mô tả. [Hướng dẫn Hỏi AI][web] · [Hướng dẫn YouTube][video]

| Lực | Phân tích |
| --- | --- |
| **Đẩy** | Nội dung dài và thuật ngữ tiếng Anh làm chậm việc tìm đoạn liên quan. Chép, chuyển tab và tìm lại chỗ cũ tạo thêm thao tác. Đây là giả định về hành vi. [Hướng dẫn Hỏi AI][web] |
| **Kéo** | Hỏi AI dùng nội dung trang, vùng bôi đen hoặc video làm điểm bắt đầu. Sinh viên có thể hỏi tiếp ở thanh bên trong lúc giữ nguồn gốc trên màn hình. [Trang tính năng][hoi] |
| **Thói quen** | Giả định người đã quen Chrome, có tab chatbot và các thao tác quen thuộc sẽ ít động lực đổi trình duyệt chỉ để tóm tắt. Gemini trong Chrome còn có thể giảm số bước ngay trong cách làm quen thuộc. [Công bố của Google][apac] |
| **Nỗi lo** | Giả định sinh viên sợ bản tóm tắt bỏ điều kiện quan trọng hoặc đánh dấu sai mốc. Cốc Cốc nêu rằng một số video mà AI không đọc được nội dung có thể không nhận được câu trả lời hoặc nhận kết quả thiếu chính xác. [Hướng dẫn YouTube][video] |

**Lực mạnh nhất là lực kéo**, theo giả định với sinh viên đã dùng Cốc Cốc. Điểm gọi AI xuất hiện ngay khi gặp đoạn khó và giảm một thao tác phải lặp nhiều lần. Với người đã có Gemini trong Chrome, lực kéo này có thể yếu hơn. Chưa có dữ liệu chuyển đổi để xếp hạng các lực. [Hướng dẫn Hỏi AI][web] · [Công bố của Google][apac]

**Tín hiệu từ người dùng thật.** Hai nhận xét công khai trên Google Play tháng 9 và tháng 11/2026 lần lượt mô tả lỗi phụ đề tùy chỉnh và đánh giá cao tiện ích khóa ứng dụng, phát nền. Đây là phản hồi về trình duyệt di động, cung cấp tín hiệu về vai trò của tiện ích tích hợp. Động cơ dùng Hỏi AI trên desktop vẫn là giả định. [Nhận xét Google Play][reviews]

## §3 Wrapper hay moat?

### Bậc 1 · Bóc tám lớp

| Lớp | Có hay không? | Bằng chứng và giới hạn |
| --- | --- | --- |
| Model nền | **Có, bên ngoài.** | Tài liệu tháng 7/2026 ghi ChatGPT mặc định và có tùy chọn Gemini. Nguồn chưa cho biết phiên bản model cụ thể hoặc cách định tuyến. [Hướng dẫn YouTube][video] |
| Giao diện và prompt | **Có.** | Có thanh bên, lệnh gợi ý, biểu tượng thanh địa chỉ và menu chuột phải. [Hướng dẫn Hỏi AI][web] |
| Quy trình | **Có, ở cấp cá nhân.** | Luồng mở nội dung → chọn đoạn hoặc video → tóm tắt, dịch hay giải thích → hỏi tiếp hoặc đối chiếu nguồn. [Trang tính năng][hoi] |
| Tích hợp vào việc hằng ngày | **Có.** | Có điểm gọi AI khi đang duyệt web desktop, chọn văn bản hoặc xem YouTube. [Trang tính năng][hoi] · [Cập nhật Dịch][translate] |
| Dữ liệu riêng của khách | **Chưa xác nhận.** | Trang hoặc video đang mở là ngữ cảnh của tác vụ. Chưa có bằng chứng công khai cho thấy Hỏi AI tích lũy dữ liệu riêng của khách làm lợi thế khó sao chép. [Trang tính năng][hoi] |
| Đánh giá chất lượng | **Chưa xác nhận ở cấp nội bộ.** | Có công bố về hạn chế với video khó đọc, nhưng chưa tìm được benchmark công khai hoặc quy trình chuyên gia chấm đầu ra của riêng Hỏi AI. [Hướng dẫn YouTube][video] |
| Kênh và lòng tin | **Có kênh. Lòng tin riêng chưa đo được.** | Hỏi AI có sẵn trên trình duyệt. Quy mô 30 triệu+ thuộc trình duyệt. Nhận xét công khai đã đọc chủ yếu nói về tiện ích duyệt web. [Trang tính năng][hoi] · [Tài liệu quy mô][scale] · [Nhận xét Google Play][reviews] |
| Phụ thuộc model | **Có.** | Người dùng có thể đổi từ ChatGPT sang Gemini trong cài đặt. Chưa rõ chi phí để Cốc Cốc đổi nhà cung cấp hoặc mức độ phụ thuộc vào từng tích hợp. [Hướng dẫn YouTube][video] |

**Nối với JTBD.** Quy trình giúp người dùng hiểu nhanh rồi quay về nguồn. Vị trí tích hợp tạo lực kéo ở thời điểm gặp đoạn khó. Giả định lớp này cũng giữ chân người dùng tốt nhất nếu họ lặp lại thao tác thường xuyên trong trình duyệt đã quen. [Hướng dẫn Hỏi AI][web] · [Hướng dẫn YouTube][video]

### Bậc 2–3 · Model ngày mai và chép trong sáu tháng

Giả sử model nền ngày mai tóm tắt, dịch và giải thích chính xác với ít chỉ dẫn hơn.

| Lớp hiện có | Model ngày mai | Đối thủ cần gì để chép trong sáu tháng? |
| --- | --- | --- |
| Model nền | **Bù model yếu** ở khâu tạo câu trả lời. Nếu nhiều model đều đủ tốt cho tác vụ chính, quyền gọi một model tốt mang lại ít khác biệt hơn. [Hướng dẫn YouTube][video] | Google đã có Gemini và Chrome. [Công bố của Google][apac] |
| Giao diện và prompt | **Bù model yếu** ở lớp mẫu lệnh. Model hiểu yêu cầu ngắn làm giảm giá trị của prompt dài soạn sẵn. Lối tắt vẫn có giá trị thao tác và được xét ở lớp tích hợp. [Hướng dẫn Hỏi AI][web] | Menu và mẫu lệnh có thể sao chép nếu có quyền tích hợp trình duyệt. Đây là giả định. |
| Quy trình | **Bền.** Người dùng vẫn cần chọn nguồn, xem câu trả lời và đối chiếu đoạn khó. [Trang tính năng][hoi] | Cần giữ ngữ cảnh và trang gốc, thử nghiệm nhiều loại trang và video. Lớp này ghép với thanh bên và điểm gọi AI. Gemini trong Chrome đã hỗ trợ tóm tắt trang và hỏi về YouTube. [Công bố của Google][apac] |
| Tích hợp hằng ngày | **Bền.** Tác vụ xảy ra ngay ở trang đang đọc. Model tốt hơn vẫn cần một điểm truy cập tại đó. [Trang tính năng][hoi] | Cần quyền tích hợp trình duyệt, xử lý tương thích với web và video, chọn điểm vào phù hợp. Google đã đưa trợ lý vào Chrome tại Việt Nam. [Công bố của Google][apac] |
| Kênh phân phối | **Bền.** Tích hợp sẵn cho phép tiếp cận người đã cài Cốc Cốc. Mức tin vào đầu ra và tỷ lệ quay lại chưa có số riêng. [Trang tính năng][hoi] · [Tài liệu quy mô][scale] | Startup cần thời gian thu hút tệp người dùng. Hãng có trình duyệt sẵn như Google có thể phân phối tính năng tương tự cho tệp của mình. Kênh ghép với quy trình khi người dùng gặp đúng điểm gọi hằng ngày. [Công bố của Google][apac] |
| Khả năng chọn nhà cung cấp | **Bền, mức thấp.** Người dùng còn quyền đổi công cụ, nhưng giá trị giảm nếu họ thấy lựa chọn mặc định đã đủ tốt. [Hướng dẫn YouTube][video] | Cần duy trì hai tích hợp ổn định khi nhà cung cấp thay đổi. Chưa có bằng chứng chi phí này đủ cao để tạo moat. |

### Bậc 4 · Kết luận

**Lớp bọc của Hỏi AI trên Cốc Cốc ở mức vừa vì quy trình tích hợp ngay vào trang, video và kênh trình duyệt vẫn giảm thao tác khi model mạnh lên, và kết luận này sai nếu thử nghiệm trên cùng tác vụ cho thấy sinh viên đang dùng Cốc Cốc hoàn thành với số thao tác tương đương trên Chrome và đa số chọn Chrome sau thời gian dùng thử ngang nhau.**

## §4 Dự đoán 6–12 tháng

**Dự đoán.** Trong khoảng **30/05–30/11/2027**, Cốc Cốc sẽ công bố ít nhất một thao tác cho phép đi từ đầu ra Hỏi AI về đúng chỗ trong nguồn, như bấm mốc để tua video hoặc bấm trích dẫn để nhảy tới đoạn trong trang.

**Cơ sở.** Dự đoán dựa vào lớp quy trình và tích hợp ở §3, mốc tóm tắt YouTube có mốc thời gian ở §1 và nỗi lo tóm tắt bỏ sót hoặc chỉ sai đoạn ở §2. Một bước quay về nguồn có thể giảm công đối chiếu. Đây là dự đoán của bài. [Cập nhật YouTube][video] · [Trang tính năng][hoi]

**Cách kiểm.** Tìm công bố sản phẩm hoặc tài liệu trợ giúp chính thức trong khoảng trên. Chỉ tính khi công bố mô tả rõ cách bấm từ câu trả lời để quay về nguồn. Việc hiển thị mốc dạng chữ chưa đạt tiêu chí.

## §5 AI log

| Việc | AI hay học viên? | Cách kiểm lại |
| --- | --- | --- |
| Chọn sản phẩm | Học viên chọn Cốc Cốc. AI đề xuất phạm vi Hỏi AI trên desktop. | AI đối chiếu đề và tài liệu công bố hai lựa chọn ChatGPT, Gemini. |
| Timeline và nguồn | AI tìm, tổng hợp và viết. | AI đối chiếu từng ngày với thông báo ra mắt, dừng sản phẩm, cập nhật Cốc Cốc và công bố Google. |
| JTBD, nhãn từng lớp, kết luận và dự đoán | AI soạn lập luận. | AI truy ngược các khẳng định đến nguồn, đánh dấu giả định hành vi và phần chưa xác nhận, rồi rà lại đủ tám lớp, bốn lực và điều kiện khiến kết luận sai. |
| Trải nghiệm | AI dùng hướng dẫn, hình minh họa chính thức và phản hồi người dùng công khai. | Chưa chạy thử trực tiếp Hỏi AI trên Cốc Cốc desktop, chưa có số đo thao tác hoặc kiểm thử với sinh viên. Phản hồi Google Play chỉ dùng để giải thích giá trị của tiện ích trình duyệt. |

[hoi]: https://coccoc.com/en/hoi-ai
[scale]: https://qc-landing-static.coccoc.com/2021/05/VIET-Credential-2025-Full.pdf
[launch]: https://press.coccoc.com/bai-viet/coc-coc-chinh-thuc-ra-mat-ai-chat-va-ai-search-toi-uu-hoa-cho-nguoi-viet/
[oldmodel]: https://blog.coccoc.com/trinh-duyet-tich-hop-chatbot-ai/
[sunset]: https://aichat.coccoc.com/
[web]: https://blog.coccoc.com/tinh-nang-hoi-ai/
[video]: https://blog.coccoc.com/hoi-ai-tom-tat-video-youtube/
[translate]: https://blog.coccoc.com/hoi-ai-dich/
[apac]: https://blog.google/products-and-platforms/products/chrome/chrome-expands-apac/
[reviews]: https://play.google.com/store/apps/details?hl=en&id=com.coccoc.trinhduyet
