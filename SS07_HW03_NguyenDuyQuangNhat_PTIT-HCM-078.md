Phân tích lỗi sai & Hiện tượng:
1. Chunk Size quá nhỏ (100 tokens): Quy trình bảo hành thường chứa các câu điều kiện dài và phức tạp. Kích thước 100 tokens (~70-80 từ) quá ngắn, làm phân mảnh một câu/điều khoản thành nhiều chunk rời rạc, gây mất ngữ cảnh toàn cục (Semantic loss).
2. Không có Overlap (Overlap = 0): Tại ranh giới cắt, vế điều kiện ("Nếu sọc màn hình sau 7 ngày...") rơi vào Chunk A, còn vế kết quả xử lý ("...thì được đổi mới") lại bị đẩy sang Chunk B. Khi người dùng truy vấn, cả 2 chunk đều thiếu ngữ cảnh toàn vẹn nên vector similarity không thể tìm ra kết quả khớp, dẫn đến LLM báo "không tìm thấy thông tin".
3. Phá vỡ cấu trúc Markdown: Dùng TokenTextSplitter mù quáng cắt ngang các tiêu đề (#, ##) hoặc bảng (table) quy định bảo hành, làm đứt gãy mối liên kết giữa thuộc tính và giá trị.

Giải pháp cấu hình Chunking tối ưu:
- Tăng Chunk Size lên 800 tokens: Đủ rộng để bao hàm trọn vẹn một mục/điều khoản bảo hành hoàn chỉnh (gồm điều kiện, thời hạn, thiết bị áp dụng và giải pháp).
- Thiết lập Overlap 150 tokens (~15-20%): Đảm bảo các thông tin nằm ở ranh giới cắt giữa 2 chunk luôn xuất hiện lặp lại ở chunk tiếp theo, duy trì tính liền mạch của câu điều kiện.
- Giữ nguyên cấu trúc Markdown: Tôn trọng cấu trúc phân cấp (Header/Paragraph) trước khi tiến hành token splitting.

Mã nguồn Java đề xuất sau khi refactor:
```java
@Service
public class DocumentIngestionService {
    @Autowired 
    private VectorStore vectorStore;

    public void ingest(Resource resource) {
        // 1. Đọc tài liệu Markdown
        MarkdownDocumentReader reader = new MarkdownDocumentReader(resource);
        List<Document> rawDocs = reader.read();

        // 2. Cấu hình Splitter tối ưu cho tài liệu quy trình CRM
        // chunkSize = 800 tokens (đủ chứa 1 điều khoản), chunkOverlap = 150 tokens (bảo toàn ranh giới)
        TokenTextSplitter splitter = new TokenTextSplitter(800, 150, 5, 10000, true);
        
        // 3. Thực hiện chia nhỏ tài liệu
        List<Document> splitDocs = splitter.apply(rawDocs);

        // 4. Lưu vào Vector Store
        vectorStore.accept(splitDocs);
    }
}