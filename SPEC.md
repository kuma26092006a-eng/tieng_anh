# SPEC.md — Đặc tả Kỹ thuật: Web Luyện Đề Tiếng Anh A1–B1 Tích hợp AI Sửa Lỗi

---

## 1. Tổng quan Sản phẩm, Khung Kiến thức A1–B1 & Luồng Người dùng

### 1.1 Mục tiêu & Nguyên tắc Thiết kế Cốt lõi
Xây dựng ứng dụng web tĩnh (Static Web App / PWA) giúp người học tự luyện đề tiếng Anh từ trình độ **A1 đến B1 (CEFR)** ngay trên điện thoại Android, bám sát khung đề 5 bài tập cố định và tích hợp AI sửa lỗi, giải thích chi tiết bằng tiếng Việt.

Các ràng buộc kiến trúc bắt buộc:
* **Mobile-First (ưu tiên màn hình dọc Android):** Tối ưu thao tác một tay trên trình duyệt di động (Chrome Android), vùng chạm tối thiểu `44×44 px`, không phát sinh thanh cuộn ngang, tự động thích ứng cho tablet và desktop.
* **Chi phí vận hành 0 đồng:** Build ra tệp tĩnh triển khai trên GitHub Pages hoặc Cloudflare Pages; không yêu cầu cơ sở dữ liệu máy chủ hay backend trả phí.
* **Offline-First & PWA:** Cài được ra màn hình chính (Add to Home Screen), cache toàn bộ giao diện và đề thi đã nạp; mọi tiến độ làm bài, bản nháp, sổ tay câu sai và cache phản hồi AI lưu cục bộ trên thiết bị.
* **Dữ liệu tách biệt mã nguồn:** Toàn bộ bộ đề lưu ở định dạng JSON chuẩn hóa, cho phép nhập (import) đề mới hoặc xuất (export) dữ liệu trực tiếp trên giao diện.
* **AI theo cơ chế BYOK + Fallback Offline:** Người dùng tự nhập API key (mặc định tương thích Gemini REST API gói miễn phí), tự cấu hình tên model (`modelName`) và URL proxy tùy chọn trong phần Cài đặt — tuyệt đối không hardcode API key hay hardcode tên model trong mã nguồn. Khi mất mạng, chưa có key hoặc hết hạn mức API, ứng dụng vẫn chấm bài và giải thích cơ bản hoàn toàn offline.
* **Giao diện & Ngôn ngữ:** Dark Mode làm mặc định (giảm mỏi mắt khi ôn luyện buổi tối), hỗ trợ chuyển Light Mode. Đề bài và ngữ liệu hoàn toàn bằng tiếng Anh chuẩn; giao diện điều khiển, hướng dẫn và giải thích lỗi bằng tiếng Việt (kèm thuật ngữ ngữ pháp tiếng Anh trong ngoặc khi cần).

### 1.2 Cấu trúc Đề thi Cố định (Bắt buộc giữ nguyên 100%)
Mỗi gói đề thi (`ExamPackage`) tuân thủ đúng 5 bài tập sau:

| Bài tập | Tiêu đề hiển thị trên đề | Cấu trúc chi tiết |
|---|---|---|
| **Exercise 1** | `GRAMMAR, VOCABULARY` | Đúng **10 câu trắc nghiệm** (`10 multiple choice sentences`), mỗi câu 4 phương án A, B, C, D. |
| **Exercise 2** | `READING` | **Part 1:** `Read the passage then answer the questions. Choose the best answer (A, B, C, D) for each question.`<br>**Part 2:** `Read the passage and fill in each blank with one suitable word. Choose the best word for each space (A, B, C or D).` |
| **Exercise 3** | `REWRITE & PARAGRAPH WRITING` | **Part 1:** `Rewrite the following sentences without changing their meaning` (tự luận ngắn).<br>**Part 2:** `Paragraph writing` (viết đoạn văn gắn với chủ đề riêng của đề thi). |
| **Exercise 4** | `Listening` | **Part 1:** Nghe chọn đáp án đúng (A, B, C, D).<br>**Part 2:** Nghe chọn True/False hoặc điền 1–2 từ còn thiếu. Hỗ trợ Audio kép (TTS đa giọng + `audioUrl` tùy chọn). |
| **Exercise 5** | `Writing` | Bộ luyện viết theo đúng **4 chủ đề cốt lõi**:<br>1. `A family member`<br>2. `Your best friend`<br>3. `Your free time`<br>4. `Your daily routine`<br>*(Hỗ trợ chọn 1 trong 4 đề khi thi thử, hoặc luyện riêng từng chủ đề từ trang chủ).* |

### 1.3 Ma trận Phân cấp Kiến thức CEFR (A1 – A2 – B1)

| Hạng mục | Trình độ A1 (Sơ cấp) | Trình độ A2 (Tiền trung cấp) | Trình độ B1 (Trung cấp) |
|---|---|---|---|
| **Ngữ pháp trọng tâm (Ex 1 & Ex 3.1)** | Hiện tại đơn, hiện tại tiếp diễn, quá khứ đơn cơ bản, *there is/are*, *can/can't*, giới từ nơi chốn/thời gian cơ bản, danh từ đếm được/không đếm được, sở hữu cách. | Quá khứ tiếp diễn, tương lai *be going to / will*, hiện tại hoàn thành cơ bản (*ever/never/since/for*), so sánh hơn & nhất, *must/have to/should*, câu điều kiện loại 1, *too/enough*, V-ing/to-V cơ bản. | Bị động các thì cơ bản, câu tường thuật cơ bản, mệnh đề quan hệ (*who/which/that/where*), *used to*, câu điều kiện loại 1 & 2, liên từ tương phản (*although/despite/in spite of*), *so...that / such...that*, phrasal verbs thông dụng. |
| **Từ vựng cốt lõi** | Gia đình, bạn bè, thói quen, trường học, đồ ăn, nhà cửa, sở thích (~500–800 từ). | Du lịch, mua sắm, sức khỏe, thời tiết, công việc cơ bản, giải trí, trải nghiệm (~1.200–1.500 từ). | Môi trường, công nghệ, học tập/kỹ năng, truyền thông, lối sống, giao tiếp xã hội (~2.200–2.500 từ). |
| **Ex 2.1 (Reading MCQ)** | 100–150 từ · 4 câu hỏi | 160–240 từ · 5 câu hỏi | 260–380 từ · 5 câu hỏi |
| **Ex 2.2 (Cloze Test)** | 80–120 từ · 5 chỗ trống | 120–180 từ · 5–6 chỗ trống | 180–250 từ · 6–8 chỗ trống |
| **Ex 3.1 (Rewrite)** | 4 câu (cấu trúc trực tiếp) | 5 câu (chuyển thì, so sánh, *too/enough*, *let's*) | 5 câu (bị động, tường thuật, mệnh đề quan hệ, *although/despite*) |
| **Ex 3.2 & Ex 5 (Writing)** | Mục tiêu 50–80 từ | Mục tiêu 80–120 từ | Mục tiêu 120–160 từ |
| **Ex 4 (Listening)** | Hội thoại/độc thoại ngắn 60–90 giây · Tốc độ mặc định `0.85x` · 4–6 câu | Hội thoại/thông báo 90–140 giây · Tốc độ mặc định `1.0x` · 6 câu | Thảo luận/phỏng vấn 140–200 giây · Tốc độ mặc định `1.0x` · 6–8 câu |
| **Thời gian Exam Mode** | 45 phút | 55 phút | 65 phút |

### 1.4 Hai Chế độ Làm bài
1. **Practice Mode (Luyện tập từng phần):**
   * Cho phép mở trực tiếp bất kỳ Exercise nào (1 đến 5) hoặc luyện riêng từng chủ đề trong Exercise 5.
   * Không ép đồng hồ đếm ngược (chỉ đếm giờ tăng dần để tham khảo).
   * Có nút **Kiểm tra câu này** / **Xem gợi ý** / **Hỏi AI giải thích ngay** sau từng câu hoặc từng phần.
2. **Exam Mode (Thi thử trọn bộ):**
   * Làm đầy đủ Exercise 1 đến Exercise 5 trong một phiên, có đồng hồ đếm ngược ở thanh tiêu đề cố định.
   * Khóa đáp án, khóa lời giải và ẩn transcript của Exercise 4 cho đến khi người dùng bấm **Nộp bài** hoặc hết giờ.
   * Tự động lưu nháp liên tục (autosave) vào bộ nhớ cục bộ sau mỗi thao tác để chống mất bài khi trình duyệt Android tải lại tab.

### 1.5 Các Luồng Người dùng Chính (User Journeys)

**Luồng 1 — Làm đề trọn bộ & Chữa bài bằng AI:**
1. Mở web (Home) → chọn trình độ (`A1`, `A2`, `B1`) → chọn bộ đề → chọn `Exam Mode`.
2. Làm bài lần lượt từ Exercise 1 đến Exercise 5 (có thể chuyển nhanh qua thanh tab hoặc Question Palette).
3. Bấm **Nộp bài** → hộp thoại xác nhận hiển thị số câu chưa làm → xác nhận nộp.
4. Hệ thống chấm tức thì phần khách quan (Ex 1, Ex 2, Ex 4, Ex 3.1 khớp chuỗi chuẩn) và hiển thị màn hình Kết quả.
5. Ở câu sai hoặc bài tự luận (Ex 3.1, Ex 3.2, Ex 5), người dùng bấm **Chấm & Giải thích bằng AI** → mở AI Tutor Drawer xem phân tích tiếng Việt, sửa lỗi chi tiết và bản viết nâng cấp.
6. Các câu sai tự động được ghi vào **Sổ tay Câu sai (Error Bank)** để ôn lại sau.

**Luồng 2 — Luyện viết nhanh theo 4 chủ đề Exercise 5:**
1. Từ màn hình Home → chọn khu vực **Luyện Viết (Exercise 5)** → chọn 1 trong 4 chủ đề (`A family member`, `Your best friend`, `Your free time`, `Your daily routine`) và chọn mức mục tiêu (`A1`, `A2`, `B1`).
2. Mở gợi ý dàn ý (`Guiding Questions`) và kho từ vựng (`Word Bank`) ngay trên màn hình viết; chạm vào từ gợi ý để chèn vào ô văn bản.
3. Viết bài với bộ đếm từ live → bấm **AI Chấm bài** (hoặc **Kiểm tra Offline** nếu không có mạng/key) → xem điểm theo 4 tiêu chí, lỗi đánh dấu trực tiếp và 2 phiên bản sửa.

**Luồng 3 — Nạp đề thi mới từ JSON:**
1. Người dùng dùng AI bên ngoài sinh tệp `.json` theo schema chuẩn → vào mục **Quản lý Đề thi** → chọn tệp `.json` hoặc dán trực tiếp nội dung JSON.
2. Trình xác thực (`ExamValidator`) kiểm tra cấu trúc 5 Exercise → báo rõ lỗi thiếu trường nếu có, hoặc lưu vào IndexedDB và đưa đề mới lên danh sách luyện ngay lập tức.

---

## 2. Kiến trúc Hệ thống & Tech Stack Miễn phí

### 2.1 Chốt Tech Stack Duy nhất
Ứng dụng sử dụng **Single Page Application (SPA) build tĩnh** tối ưu cho AI coding agent (Antigravity) kiểm soát chặt kiểu dữ liệu và build gói siêu nhẹ cho điện thoại:

| Thành phần | Công nghệ lựa chọn | Lý do chọn |
|---|---|---|
| **Build Tool** | Vite 6 | Build nhanh, tự tách chunk (code-splitting), hỗ trợ PWA tốt. |
| **UI Framework** | React 19 + TypeScript (`strict: true`) | Kiểm tra lỗi kiểu dữ liệu ngay lúc biên dịch, dễ tách từng Exercise thành module độc lập. |
| **Styling** | Tailwind CSS v4 | Tối ưu mobile-first, hỗ trợ Dark Mode bằng class `dark`, không phình CSS. |
| **Routing** | `react-router-dom` (`HashRouter`) | Tương thích 100% với GitHub Pages subpath (`user.github.io/repo/#/exam/...`) mà không bị lỗi 404 khi F5. |
| **PWA & Offline** | `vite-plugin-pwa` (Workbox) | Tự sinh Service Worker và `manifest.json`, precache app shell chạy hoàn toàn offline. |
| **Storage** | `idb` (wrapper nhỏ cho IndexedDB) + `localStorage` | `localStorage` lưu cấu hình nhẹ (theme, settings, API key); `IndexedDB` lưu bộ đề import, lịch sử làm bài, bài viết dài và cache AI (không bị giới hạn 5MB). |
| **Icons** | `lucide-react` | Gọn nhẹ, sắc nét trên màn hình DPI cao của điện thoại, tree-shake tốt. |
| **Validation** | `zod` | Kiểm tra cả file JSON đề thi import lẫn JSON phản hồi từ AI trước khi render. |

### 2.2 Kiến trúc Quản lý Trạng thái (State Management)
Sử dụng **Zustand** tách thành 4 store độc lập:
* `useSettingsStore`: Lưu theme (`dark`/`light`), cỡ chữ (`sm`/`md`/`lg`), AI config (`apiKey`, `modelName`, `proxyUrl`, `temperature`), cấu hình TTS (`voiceURI`, `defaultRate`).
* `useExamLibraryStore`: Danh sách bộ đề tích hợp sẵn (`bundled`) + bộ đề người dùng import (`custom`), lọc theo trình độ `A1 | A2 | B1`.
* `useSessionStore`: Trạng thái phiên làm bài đang diễn ra (`examId`, `mode`, `currentExercise`, `answers`, `flaggedQuestions`, `timeRemainingSec`, `audioPlayCounts`, `submittedAt`, `autoScore`, `aiEvaluations`). Tự động đồng bộ xuống IndexedDB (debounce `500ms` khi gõ văn bản, tức thì khi chọn trắc nghiệm).
* `useErrorBankStore`: Danh sách câu trả lời sai theo từng kỹ năng, trạng thái ôn tập (`new` / `reviewing` / `mastered`), số lần làm sai.

### 2.3 Kiến trúc PWA & Chiến lược Cache
* **Precache (App Shell):** Toàn bộ `index.html`, JS/CSS bundle, icon và bộ đề mặc định (tối thiểu 3 đề mẫu: 1 A1, 1 A2, 1 B1) được Workbox precache ngay lần mở đầu tiên.
* **Runtime Cache:** Các tệp audio ngoài (nếu `audioUrl` được cung cấp) dùng chiến lược `CacheFirst` với thời hạn 30 ngày.
* **Cập nhật phiên bản:** Hiển thị thanh thông báo nhỏ *"Đã có phiên bản mới — Chạm để cập nhật"* khi Service Worker phát hiện build mới, tránh tự reload làm gián đoạn phiên làm bài đang dở.

### 2.4 Luồng Dữ liệu Tổng thể
1. **Lớp Dữ liệu Đề thi (Static JSON + IndexedDB):** Khi mở đề, `ExamLoader` đọc đề built-in qua dynamic `import()` (lazy-load) hoặc truy vấn `IndexedDB` cho đề import.
2. **Lớp Thực thi & Chấm tự động (Client Engine):** Toàn bộ xử lý chọn đáp án, chuẩn hóa chuỗi Ex 3.1, đếm từ Ex 3.2/5, chạy Web Speech API Ex 4 và tính điểm khách quan diễn ra 100% cục bộ không cần mạng.
3. **Lớp AI Gateway (`services/ai/aiClient.ts`):**
   * Trước khi gọi mạng, kiểm tra bảng `ai_cache` trong IndexedDB bằng khóa băm (`hash`). Nếu trùng khớp → trả kết quả ngay trong dưới `50ms`, không tốn quota API.
   * Nếu chưa có cache → gửi yêu cầu HTTPS `POST` tới Gemini REST API trực tiếp (kèm `x-goog-api-key` ở header) HOẶC gửi tới `proxyUrl` (Cloudflare Workers) nếu người dùng cấu hình.
   * Phản hồi thô đi qua `ResilientJsonParser` + `Zod` schema validation → lưu vào `ai_cache` → render lên `AITutorDrawer`.

---

## 3. Sitemap, Layout Mobile-First & Wireframe Mô tả Chi tiết

### 3.1 Sitemap & Routes (HashRouter)
* `/#/` — **Trang chủ (Home / Dashboard)**
* `/#/exams` — **Thư viện Đề thi & Quản lý JSON (Import/Export)**
* `/#/exam/:examId/:mode` — **Không gian Làm bài (Exam Workspace)** (`mode`: `practice` | `exam`)
* `/#/writing-hub` — **Khu vực Luyện riêng 4 chủ đề Exercise 5**
* `/#/result/:attemptId` — **Màn hình Kết quả, Chi tiết Chấm điểm & AI Tutor**
* `/#/errors` — **Sổ tay Câu sai (Error Bank) & Ôn tập nhanh**
* `/#/settings` — **Cài đặt (Giao diện, AI Key, Model, Giọng đọc, Sao lưu dữ liệu)**

### 3.2 Quy chuẩn Giao diện Mobile-First
* **Hệ màu mặc định (Dark Mode):**
  * Nền chính: `#0F172A` (Slate 900)
  * Nền thẻ (Card): `#1E293B` (Slate 800), viền `#334155` (Slate 700)
  * Chữ chính: `#F8FAFC`, chữ phụ: `#94A3B8`
  * Điểm nhấn chính (Primary): `#38BDF8` (Sky 400) hoặc `#6366F1` (Indigo 400)
  * Đúng / Sai / Cảnh báo: `#22C55E` / `#EF4444` / `#F59E0B`
* **Typography:** Font hệ thống không chân rõ nét (`Inter`, `system-ui`), cỡ chữ nội dung đề thi mặc định `16px` (`line-height: 1.65`) — cho phép phóng lớn `18px` / `20px` trong Cài đặt.
* **Khung bố cục:** `max-w-3xl mx-auto` căn giữa trên desktop, `px-4` trên mobile, hỗ trợ `env(safe-area-inset-bottom)` cho thanh điều hướng dưới trên Android có thanh cử chỉ.
* **Thanh điều hướng dưới (Bottom Nav Bar):** Hiển thị ở các trang ngoài phiên thi gồm 4 mục chạm nhanh: `Trang chủ`, `Kho đề`, `Lỗi sai`, `Cài đặt` (ẩn đi khi đang vào Exam Workspace để tối đa hóa không gian đọc đề).

### 3.3 Wireframe Mô tả Chi tiết từng Màn hình

#### A. Trang chủ (Home / Dashboard)
1. **Header gọn:** Tên app + huy hiệu trạng thái AI (chấm xanh `AI Sẵn sàng` hoặc chấm xám `Chế độ Offline` — chạm vào mở nhanh Cài đặt AI) + nút chuyển Dark/Light Mode.
2. **Thẻ "Tiếp tục làm bài" (chỉ hiện nếu có phiên dở dang):** Tên đề, trình độ, tiến độ `x/y câu`, nút `Tiếp tục ngay`.
3. **Bộ lọc trình độ nhanh:** 3 nút chọn lớn dạng pill (`A1`, `A2`, `B1`) kèm danh sách đề thi tương ứng, mỗi thẻ đề hiển thị: Tiêu đề, nhãn CEFR, điểm cao nhất đã đạt, 2 nút hành động `Thi thử` và `Luyện từng phần`.
4. **Lối tắt Exercise 5 (Writing 4 chủ đề):** Lưới 2×2 hiển thị trực tiếp 4 thẻ:
   * `1. A family member`
   * `2. Your best friend`
   * `3. Your free time`
   * `4. Your daily routine`
5. **Tóm tắt nhanh:** 3 ô thống kê nhỏ (Đề đã hoàn thành, Câu sai cần ôn, Chuỗi ngày học).

#### B. Không gian Làm bài (Exam Workspace)
1. **Sticky Top Bar (cao `56px`):**
   * Trái: Nút quay lại (có cảnh báo lưu nháp) + nhãn trình độ (`A2`).
   * Giữa: Đồng hồ đếm ngược (Exam Mode) hoặc tiến độ `14/32` (Practice Mode).
   * Phải: Nút mở **Question Palette** (biểu tượng lưới) + nút **Nộp bài**.
2. **Thanh chuyển Exercise 1–5 (cuộn ngang mượt):** 5 tab ngắn gọn: `Ex 1: Gram/Vocab`, `Ex 2: Reading`, `Ex 3: Rewrite/Para`, `Ex 4: Listening`, `Ex 5: Writing`. Mỗi tab có chấm trạng thái (trống / đang làm / hoàn thành).
3. **Vùng nội dung chính (tùy biến theo Exercise):**
   * **Ex 2 (Reading — Thiết kế riêng cho màn hình dọc):** Có thanh chuyển nhanh 2 chế độ xem:
     * *Chế độ Đọc song song (Split Collapsible):* Đoạn văn nằm ở hộp cố định nửa trên (có tay cầm kéo gọn hoặc nút `Thu gọn bài đọc` / `Mở rộng`), câu hỏi cuộn độc lập bên dưới.
     * *Chế độ Tab:* Chuyển 1 chạm giữa tab `Đoạn văn` và tab `Câu hỏi` để người dùng màn hình nhỏ đọc thoải mái không chật.
   * **Ex 4 (Listening — Mini Audio Bar dính ngay dưới Top Bar):** Nút Play/Pause lớn, thanh tiến độ theo segment, nút chọn tốc độ (`0.75x`, `1.0x`, `1.25x`), bộ đếm lượt nghe (`Lượt nghe: 1/2` ở Exam Mode hoặc không giới hạn ở Practice Mode), nút `Transcript` (chỉ mở khóa sau khi nộp bài hoặc ở Practice Mode).
   * **Ex 3.2 & Ex 5 (Writing Workspace):**
     * Đề bài + thanh tiến độ số từ live (ví dụ: `64 / 80–120 từ`, đổi màu xanh khi đạt ngưỡng).
     * Cụm nút kéo mở (Accordion) không chiếm diện tích: `Dàn ý gợi ý (Guiding Questions)`, `Kho từ vựng (Word Bank — chạm để chèn)`, `Checklist tự kiểm tra`.
     * Ô nhập văn bản `<textarea>` tự giãn chiều cao, có nút hoàn tác và trạng thái `Đã lưu nháp`.
4. **Bottom Navigation của Workspace:** Nút `Phần trước` / `Phần tiếp theo` cố định ở đáy màn hình.
5. **Question Palette (Bottom Sheet trượt từ dưới lên):** Lưới số thứ tự toàn bộ câu hỏi nhóm theo Exercise 1–5, mã màu phân biệt: Chưa làm (xám), Đã làm (xanh dương), Đánh dấu xem lại (vàng cam). Chạm số câu sẽ cuộn mượt tới đúng câu đó.

#### C. Màn hình Kết quả & AI Tutor Drawer
1. **Thẻ Tổng quan Điểm số:** Tách rõ **Điểm tự động (Khách quan)** và **Điểm tự luận (AI chấm)**, thanh phân tích tỷ lệ đúng theo từng Exercise (1 đến 5) và các nút lọc xem lại: `Tất cả`, `Chỉ câu sai`, `Phần tự luận`.
2. **Danh sách Xem lại chi tiết:** Mỗi câu hiển thị đáp án người dùng chọn, đáp án đúng, nút giải thích nhanh từ JSON và nút nổi bật **Hỏi AI phân tích lỗi** (với Ex 3.1, 3.2, 5 là nút **Chấm & Sửa bài bằng AI**).
3. **AI Tutor Drawer (Bottom Sheet chiếm 85% chiều cao trên mobile, Side Panel 440px trên desktop):**
   * Hiển thị phân tích có cấu trúc bằng tiếng Việt (không đổ một khối chữ dài).
   * Với Ex 3.1: Hiện thanh so sánh diff xanh/đỏ giữa câu người dùng viết và câu chuẩn.
   * Với Ex 3.2 & Ex 5: Hiện 4 thanh điểm Rubric, đoạn văn của người dùng có gạch chân màu lỗi (chạm vào từ gạch chân hiện thẻ giải thích lỗi), tab chuyển xem `Bản sửa giữ nguyên ý` và `Bản nâng cấp +1 trình độ`.
   * Phía dưới Drawer có ô hỏi đáp ngắn (Follow-up) cho phép hỏi thêm tối đa 2 câu liên quan trực tiếp đến câu đang xem.

#### D. Sổ tay Câu sai, Quản lý Đề thi & Cài đặt
* **Error Bank:** Lọc theo kỹ năng (`Grammar`, `Vocab`, `Reading`, `Cloze`, `Rewrite`, `Listening`) và trình độ; nút **Luyện lại 10 câu sai gần nhất**.
* **Exam Manager:** Danh sách đề có sẵn + nút `Import JSON` (chọn file hoặc dán văn bản), nút `Tải đề mẫu JSON`, nút `Xuất toàn bộ tiến độ (Backup)` / `Khôi phục`.
* **Settings:**
  * Giao diện: Dark/Light, cỡ chữ (`Nhỏ` / `Vừa` / `Lớn`).
  * Cấu hình AI: Ô nhập `API Key` (dạng password có nút hiện/ẩn), ô nhập `Model Name` (cho phép nhập tự do, không khóa cứng), ô tùy chọn `Custom Proxy URL`, nút `Kiểm tra kết nối AI`.
  * Giọng đọc TTS: Chọn giọng tiếng Anh có sẵn trên máy (`en-US`, `en-GB`), tốc độ mặc định, nút `Nghe thử`.
  * Dữ liệu: Hiển thị dung lượng cache, nút `Xóa cache AI`, nút `Đặt lại toàn bộ dữ liệu` (có xác nhận 2 bước).

---

## 4. Đặc tả Chức năng Chi tiết từng Exercise (1 → 5)

### 4.1 Exercise 1: GRAMMAR, VOCABULARY
* **Cấu trúc:** Bắt buộc đúng 10 câu hỏi (`items.length === 10`), đánh số `1` đến `10`. Mỗi câu có 4 lựa chọn `A, B, C, D` dạng nút lớn toàn chiều rộng để dễ chạm bằng ngón cái.
* **Trạng thái từng câu:**
  * `unanswered`: Viền trung tính.
  * `selected`: Viền xanh dương nổi bật (trong Exam Mode chưa lộ đúng/sai).
  * `correct` / `incorrect`: Hiện sau khi nộp bài (Exam Mode) hoặc bấm `Kiểm tra` (Practice Mode). Đáp án đúng tô viền xanh lá kèm biểu tượng tích; đáp án chọn sai tô viền đỏ kèm dấu chéo.
* **Tính năng bổ trợ:** Nút gắn cờ `Xem lại sau` ở góc mỗi câu; hiển thị nhãn chủ điểm (`grammarPoint`) sau khi nộp bài.

### 4.2 Exercise 2: READING
Gồm 2 phần con tách biệt rõ ràng bằng tiêu đề chuẩn tiếng Anh của đề:

* **Part 1 — Reading Comprehension (`Read the passage then answer the questions...`):**
  * Hiển thị tiêu đề bài đọc và các đoạn văn đánh dấu chỉ số đoạn (`[P1]`, `[P2]`...) để dễ đối chiếu.
  * Sau khi nộp bài, mỗi câu hỏi có nút **Xem bằng chứng trong bài**: bấm vào sẽ tự động cuộn lên bài đọc và tô sáng màu vàng đúng chuỗi `evidenceQuote`.
* **Part 2 — Cloze Test (`Read the passage and fill in each blank...`):**
  * Trong đoạn văn, các chỗ trống hiển thị dạng nút tương tác nổi bật, ví dụ `[ (1) _____ ]`. Khi người dùng chọn đáp án cho câu `(1)`, từ đã chọn điền trực tiếp vào chỗ trống trong đoạn văn để người học đọc kiểm tra độ trôi chảy của cả câu.
  * Chạm trực tiếp vào chỗ trống `[ (3) _____ ]` trong bài đọc sẽ tự động cuộn và làm nổi bật nhóm phương án A/B/C/D của câu số 3.
  * Hỗ trợ đầy đủ highlight giải thích collocation/ngữ cảnh sau khi nộp bài.

### 4.3 Exercise 3: Rewrite & Paragraph Writing

#### Part 1: `Rewrite the following sentences without changing their meaning`
* **Giao diện từng câu:**
  * Câu gốc (`originalSentence`).
  * Gợi ý bắt đầu câu hoặc từ khóa bắt buộc nếu có (`promptPrefix` hoặc `requiredWord`). Nếu `prefillPrefix: true`, điền sẵn đầu câu vào ô input.
  * Ô nhập văn bản một dòng/đa dòng gọn, tắt `autocapitalize` cứng và không chặn bàn phím tiếng Anh trên Android.
* **Quy tắc chuẩn hóa & chấm tự động (`normalizeSentence`):**
  1. Cắt khoảng trắng đầu/cuối (`trim`) và gộp nhiều khoảng trắng liên tiếp thành 1 dấu cách.
  2. Chuẩn hóa dấu nháy cong (`’`, `‘`) thành nháy thẳng (`'`).
  3. Không phân biệt hoa/thường toàn câu (nhưng lưu bản gốc để AI góp ý viết hoa tên riêng nếu cần).
  4. Bỏ dấu chấm câu cuối câu (`.`, `!`, `?`) khi so khớp tự động.
  5. Bảng chuẩn hóa dạng viết tắt tương đương hai chiều trước khi so khớp exact match: `don't` ↔ `do not`, `doesn't` ↔ `does not`, `didn't` ↔ `did not`, `isn't` ↔ `is not`, `aren't` ↔ `are not`, `wasn't` ↔ `was not`, `weren't` ↔ `were not`, `haven't` ↔ `have not`, `hasn't` ↔ `has not`, `hadn't` ↔ `had not`, `won't` ↔ `will not`, `can't` ↔ `cannot`/`can not`, `couldn't` ↔ `could not`, `shouldn't` ↔ `should not`, `wouldn't` ↔ `would not`, `i'm` ↔ `i am`, `you're` ↔ `you are`.
* **Xử lý nhiều đáp án hợp lệ:** Mỗi câu có mảng `acceptedAnswers: string[]`. Nếu câu sau chuẩn hóa khớp với bất kỳ phần tử nào → chấm ngay `exact_match`. Nếu không khớp và câu không rỗng → gắn nhãn `pending_ai` (chờ AI kiểm tra `valid_paraphrase`) hoặc chấm theo độ tương đồng Offline Fallback nếu không có AI.

#### Part 2: `Paragraph writing`
* **Mục đích:** Viết 1 đoạn văn gắn với tình huống cụ thể của từng bộ đề, tách biệt với 4 chủ đề cố định ở Exercise 5.
* **Chức năng & Edge Cases:**
  * Bộ đếm từ chính xác: `text.trim().split(/\s+/).filter(Boolean).length`.
  * Hiển thị dải mục tiêu số từ theo trình độ (`A1: 50–80`, `A2: 80–120`, `B1: 120–160`).
  * Giới hạn ký tự an toàn: Cảnh báo nếu bài viết vượt quá `2.500` ký tự.
  * Cho phép dán (paste) văn bản, tự động lọc ký tự điều khiển ẩn.
  * Nút bật/tắt `Guiding Questions`, `Word Bank` (chạm từ để chèn vào vị trí con trỏ hiện tại) và `Checklist tự rà soát`.

### 4.4 Exercise 4: Listening
* **Cấu trúc bài nghe:** Hỗ trợ 3 dạng câu hỏi: `mcq` (A/B/C/D), `true_false` (`True`/`False`), và `fill_blank` (điền 1–2 từ, chuẩn hóa chữ thường + cho phép nhiều biến thể như `"15"` / `"fifteen"` trong `acceptedAnswers`).
* **Kiến trúc Audio Kép (Dual Audio Engine):**
  1. **Ưu tiên 1 — File âm thanh (`audioUrl` nếu có và tải thành công):** Thẻ HTML5 `<audio>` kèm `playbackRate` (`0.75`, `1.0`, `1.25`), tua lùi 5 giây (`-5s`). Nếu tải lỗi → tự động chuyển sang Ưu tiên 2 và báo nhỏ *"Đang dùng giọng đọc thiết bị"*.
  2. **Ưu tiên 2 (Mặc định) — Web Speech API (`window.speechSynthesis`):** Đọc tuần tự `transcriptSegments`, tự gán giọng nam/nữ tiếng Anh (`en-US`/`en-GB`) khác nhau cho từng nhân vật hội thoại, hiển thị tiến độ theo segment (`Đoạn 3 / 8`).
* **Xử lý Edge Cases trên Android:**
  * **Android tắt màn hình / chuyển tab:** Lắng nghe `document.visibilitychange`; khi tab ẩn, tự động tạm dừng (`cancel`) và lưu `currentSegmentIndex` để không chạy trôi lượt nghe.
  * **Lỗi kẹt `speechSynthesis` trên Chrome Android:** Có cơ chế watchdog và `speechSynthesis.cancel()` sạch trước khi phát mới.
  * **Thiết bị thiếu gói giọng tiếng Anh:** Nếu `getVoices()` không có giọng `en-*` sau timeout `1.5s`, hiện hướng dẫn bật Google Speech Services và tự mở nút **Chế độ Đọc Transcript thay thế**.
* **Transcript & Highlight:** Sau khi nộp bài (hoặc ở Practice Mode), hiện kịch bản hội thoại; chạm vào bất kỳ câu thoại nào sẽ đọc lại đúng câu đó và tô sáng câu chứa đáp án (`linkedQuestionIds`).

### 4.5 Exercise 5: Writing (4 Chủ đề Cố định)
* **Giữ nguyên 4 chủ đề cốt lõi bắt buộc:**
  1. `family_member` — **1. A family member**
  2. `best_friend` — **2. Your best friend**
  3. `free_time` — **3. Your free time**
  4. `daily_routine` — **4. Your daily routine**
* **Tách biệt vai trò với Exercise 3.2:**
  * Ở `Exam Mode`: Đề thi khóa sẵn 1 chủ đề chỉ định HOẶC cho thí sinh tự chọn 1 trong 4 chủ đề (mặc định cho chọn 1 trong 4).
  * Ở `Writing Hub` (lối tắt từ Home): Luyện độc lập cả 4 chủ đề ở bất kỳ trình độ `A1`, `A2`, `B1` nào, lưu lịch sử nhiều lần viết để theo dõi tiến bộ.
* **Công cụ hỗ trợ:** Tương tự Ex 3.2 (bộ đếm từ live, chèn từ `Word Bank` một chạm, checklist, tự động lưu nháp theo `examId + topicId`, xem bài mẫu đối chiếu sau khi nộp).

---

## 5. Đặc tả Hệ thống AI Sửa lỗi & Giải thích (AI Tutor & Grader Engine)

### 5.1 Kiến trúc Kết nối AI (BYOK & Không Hardcode Model)
* **Cấu hình động từ `useSettingsStore`:**
  * `apiKey`: Lưu trong `localStorage` trên máy người dùng. Không log ra console và không xuất vào file backup.
  * `modelName`: Chuỗi cấu hình tự do do người dùng nhập trong Cài đặt. Nếu trống hoặc `apiKey` trống → chuyển mượt sang **Fallback Offline**.
  * `proxyUrl` (tùy chọn): Nếu người dùng nhập URL proxy (như Cloudflare Workers), request gửi tới `proxyUrl`.
* **Endpoint mặc định (Direct Gemini REST API):**
  `POST https://generativelanguage.googleapis.com/v1beta/models/${encodeURIComponent(modelName)}:generateContent`
  * Header: `Content-Type: application/json`, `x-goog-api-key: ${apiKey}`
  * Body kích hoạt `generationConfig: { temperature: 0.2, responseMimeType: "application/json" }` cho các tác vụ chấm điểm có cấu trúc.

### 5.2 Hành vi AI Chuyên biệt cho từng Exercise

| Exercise | Đầu vào gửi AI | Đầu ra AI hiển thị cho người học |
|---|---|---|
| **Ex 1 (Grammar/Vocab)** | Trình độ CEFR, câu hỏi, 4 lựa chọn, đáp án đúng, đáp án đã chọn. | Tại sao chọn sai, tại sao đáp án đúng chính xác + công thức ngữ pháp/ngữ cảnh từ vựng, mẹo tránh bẫy, ví dụ mới đúng trình độ. |
| **Ex 2.1 & 2.2 (Reading & Cloze)** | Trình độ, đoạn văn, câu hỏi/chỗ trống, 4 phương án, đáp án đúng & đã chọn. | Trích dẫn nguyên văn `evidenceQuote` để UI tô sáng, giải thích collocation/liên từ, lý do loại trừ phương án nhiễu. |
| **Ex 3.1 (Rewrite)** | Trình độ, câu gốc, gợi ý đầu câu, mảng `acceptedAnswers`, câu người dùng viết. | Phân loại 4 mức (`exact_match`, `valid_paraphrase`, `minor_error`, `incorrect`), điểm `0`/`0.5`/`1.0`, diff xanh/đỏ theo từ, công thức chuyển đổi. |
| **Ex 3.2 & Ex 5 (Writing)** | Trình độ, đề bài, mục tiêu số từ, toàn bộ bài viết. | Điểm tổng (thang 10) + 4 tiêu chí Rubric (0–2.5/tiêu chí), lỗi gạch chân trực tiếp (`original`, `correction`, `category`, `explanationVi`), **Bản sửa tự nhiên giữ nguyên ý** và **Bản nâng cấp +1 bậc CEFR**, 2–3 lời khuyên ngắn. |
| **Ex 4 (Listening)** | Trình độ, câu hỏi, đoạn `transcriptSegments` liên quan, đáp án đúng & đã chọn. | Chỉ rõ câu thoại chứa đáp án, giải thích paraphrase, chỉ ra bẫy nghe nhầm/nối âm cơ bản. |

### 5.3 System Prompt & User Prompt Templates

#### Template A — System Prompt Chung cho AI Tutor
```text
You are an expert, supportive English teacher for Vietnamese learners at CEFR levels A1 to B1.
Rules:
1. All explanations, feedback, and tips MUST be written in clear, natural, beginner-friendly Vietnamese. Keep English grammar terms in parentheses only when helpful (e.g., "thì hiện tại hoàn thành (Present Perfect)").
2. Keep feedback concise, encouraging, and directly tailored to the learner's target CEFR level ({{level}}). Do not overwhelm an A1 learner with C1 grammar jargon.
3. For Rewrite and Writing tasks, accept valid British or American English equally and accept alternative grammatically correct paraphrases that preserve the original meaning.
4. NEVER fabricate quotes that do not exist in the provided passage or transcript.
5. Output ONLY valid JSON strictly matching the requested schema. Do not wrap in markdown code fences or add extra commentary outside the JSON object.
```

#### Template B — User Prompt: Chấm câu Viết lại (Ex 3.1)
```text
Task: Grade and explain a sentence rewrite exercise (CEFR {{level}}).
Original sentence: "{{originalSentence}}"
Constraint / Prompt prefix: "{{promptHint}}"
Reference answers: {{acceptedAnswersJson}}
Learner's answer: "{{userAnswer}}"

Return JSON matching this exact schema:
{
  "verdict": "exact_match" | "valid_paraphrase" | "minor_error" | "incorrect",
  "score": 0 | 0.5 | 1,
  "suggestedAnswer": "string",
  "grammarRuleVi": "string",
  "explanationVi": "string",
  "wordMistakes": [
    { "wrong": "string", "correct": "string", "reasonVi": "string" }
  ]
}
```

#### Template C — User Prompt: Chấm & Sửa bài Viết (Ex 3.2 & Ex 5)
```text
Task: Grade and correct an English writing submission for CEFR {{level}}.
Prompt: "{{writingPrompt}}"
Target word range: {{minWords}}-{{maxWords}} words.
Actual word count: {{actualWordCount}} words.
Learner's submission:
"""
{{userText}}
"""

Grading Rubric (each 0 to 2.5, total 0 to 10):
- taskAchievement: Answers the prompt completely and stays on topic.
- coherence: Logical flow, clear paragraphing, appropriate linking words for {{level}}.
- vocabulary: Appropriate word choice, spelling, and range for {{level}}.
- grammar: Tense accuracy, sentence structure, punctuation for {{level}}.

Return JSON matching this exact schema:
{
  "overallScore": number,
  "estimatedCefr": "Pre-A1" | "A1" | "A2" | "B1" | "B1+",
  "rubric": {
    "taskAchievement": { "score": number, "commentVi": "string" },
    "coherence": { "score": number, "commentVi": "string" },
    "vocabulary": { "score": number, "commentVi": "string" },
    "grammar": { "score": number, "commentVi": "string" }
  },
  "inlineErrors": [
    {
      "original": "exact substring from learner's submission",
      "correction": "corrected phrase",
      "category": "grammar" | "vocabulary" | "spelling" | "punctuation" | "naturalness",
      "explanationVi": "string"
    }
  ],
  "naturalRevision": "string",
  "upgradedVersion": {
    "targetLevel": "A2" | "B1" | "B2",
    "text": "string",
    "highlightsVi": ["string"]
  },
  "actionableTipsVi": ["string"]
}
```

#### Template D — User Prompt: Giải thích Trắc nghiệm (Ex 1, Ex 2, Ex 4)
```text
Task: Explain an English {{exerciseType}} question (CEFR {{level}}).
Context / Passage / Transcript (if applicable):
"""
{{contextText}}
"""
Question: "{{questionPrompt}}"
Options: {{optionsJson}}
Correct answer: "{{correctAnswer}}"
Learner's answer: "{{userAnswer}}"

Return JSON matching this exact schema:
{
  "summaryVi": "string",
  "whyUserWrongVi": "string",
  "whyCorrectVi": "string",
  "evidenceQuote": "string",
  "distractorNoteVi": "string",
  "memoryTipVi": "string",
  "extraExampleEn": "string",
  "extraExampleVi": "string"
}
```

#### Template E — Hỏi đáp nối tiếp (Follow-up)
* Giới hạn tối đa **2 lượt hỏi tiếp** cho mỗi câu hỏi; gửi kèm ngữ cảnh câu hỏi + phản hồi JSON trước đó + câu hỏi người dùng; trả lời văn bản thuần tối đa ~120 từ tiếng Việt.

### 5.4 Xử lý Độ tin cậy, Cache & Quản trị Lỗi API
1. **Resilient JSON Parser (`parseAiJson`):** Thử `JSON.parse(rawText)` → nếu lỗi, lọc markdown fence hoặc cặp `{ ... }` ngoài cùng → kiểm tra bằng `Zod` schema và điền giá trị mặc định an toàn cho trường tùy chọn.
2. **Chống gọi lặp & Cache thông minh:** Khóa cache `hash(taskType + examId + questionId + normalizedUserAnswer + level + modelName)`; khóa nút bấm + debounce `300ms`; hỗ trợ `AbortController` với timeout `30s` và nút hủy.
3. **Retry & Backoff:** Tự động thử lại tối đa 1 lần (sau `1.5s`) với lỗi `500`/`503`/mạng chập chờn. Không retry với `400`, `401`, `403`, `404`, `429`.
4. **Thông báo lỗi tiếng Việt rõ ràng:** Phân biệt rõ lỗi sai API Key (`401/403`), sai `Model Name` (`404`), hết quota miễn phí (`429`) và mất mạng (`Offline`).

### 5.5 Cơ chế Fallback Offline / Không có API Key (Bắt buộc)
* **Ex 1, Ex 2, Ex 4:** Chấm 100% theo `answerKey`, hiện `explanationVi`, `distractorNotes`, tô sáng `evidenceQuote` / `linkedQuestionIds`.
* **Ex 3.1 (Rewrite):** So khớp sau `normalizeSentence`; nếu chưa khớp, tính Levenshtein word-level tạo diff xanh/đỏ với `acceptedAnswers[0]` và hiện `explanationVi`.
* **Ex 3.2 & Ex 5 (Writing):** Chạy `runOfflineWritingCheck` kiểm tra số từ, số câu, viết hoa đầu câu, dấu kết câu, tỷ lệ dùng từ trong `wordBank` & từ nối cơ bản; hiển thị `sampleAnswer` song song với bảng tự chấm Checklist 4 tiêu chí.

---

## 6. Cấu trúc Dữ liệu JSON Chuẩn & TypeScript Interfaces

### 6.1 TypeScript Interfaces (`src/types/exam.ts`)

```typescript
export type CEFRLevel = 'A1' | 'A2' | 'B1';
export type ChoiceKey = 'A' | 'B' | 'C' | 'D';
export type WritingTopicId =
  | 'family_member'
  | 'best_friend'
  | 'free_time'
  | 'daily_routine';

export interface ExamPackage {
  schemaVersion: '1.0';
  id: string;
  title: string;
  level: CEFRLevel;
  topic: string;
  estimatedMinutes: number;
  createdAt: string;
  source?: 'bundled' | 'imported';
  exercises: {
    exercise1: Exercise1GrammarVocab;
    exercise2: Exercise2Reading;
    exercise3: Exercise3RewriteAndParagraph;
    exercise4: Exercise4Listening;
    exercise5: Exercise5Writing;
  };
}

export interface MCQOption {
  key: ChoiceKey;
  text: string;
}

export interface Exercise1Item {
  id: string;
  number: number; // 1..10
  prompt: string;
  options: [MCQOption, MCQOption, MCQOption, MCQOption];
  correctAnswer: ChoiceKey;
  skillTag: 'grammar' | 'vocabulary';
  grammarPoint: string;
  explanationVi: string;
  distractorNotes?: Partial<Record<ChoiceKey, string>>;
}

export interface Exercise1GrammarVocab {
  title: 'GRAMMAR, VOCABULARY';
  instruction: string;
  items: Exercise1Item[]; // Bắt buộc đúng 10 phần tử
}

export interface ReadingComprehensionQuestion {
  id: string;
  number: number;
  prompt: string;
  options: [MCQOption, MCQOption, MCQOption, MCQOption];
  correctAnswer: ChoiceKey;
  evidenceQuote: string;
  explanationVi: string;
  distractorNotes?: Partial<Record<ChoiceKey, string>>;
}

export interface ReadingClozeBlank {
  id: string;
  blankNumber: number;
  options: [MCQOption, MCQOption, MCQOption, MCQOption];
  correctAnswer: ChoiceKey;
  explanationVi: string;
  distractorNotes?: Partial<Record<ChoiceKey, string>>;
}

export interface Exercise2Reading {
  title: 'READING';
  part1: {
    instruction: string;
    passageTitle: string;
    paragraphs: string[];
    questions: ReadingComprehensionQuestion[];
  };
  part2: {
    instruction: string;
    passageTitle: string;
    passageWithBlanks: string;
    blanks: ReadingClozeBlank[];
  };
}

export interface RewriteItem {
  id: string;
  number: number;
  originalSentence: string;
  promptPrefix?: string;
  requiredWord?: string;
  prefillPrefix?: boolean;
  acceptedAnswers: string[];
  grammarPoint: string;
  explanationVi: string;
}

export interface WritingRubricConfig {
  minWords: number;
  maxWords: number;
  criteriaWeights: {
    taskAchievement: number;
    coherence: number;
    vocabulary: number;
    grammar: number;
  };
}

export interface WritingPromptBlock {
  id: string;
  prompt: string;
  guidingQuestions: string[];
  wordBank: string[];
  checklistVi: string[];
  rubric: WritingRubricConfig;
  sampleAnswer: string;
  sampleNotesVi?: string;
}

export interface Exercise3RewriteAndParagraph {
  title: 'REWRITE & PARAGRAPH WRITING';
  part1: {
    instruction: string;
    items: RewriteItem[];
  };
  part2: {
    instruction: string;
    writingTask: WritingPromptBlock;
  };
}

export interface TranscriptSegment {
  id: string;
  speaker: string;
  voiceHint: 'male_us' | 'female_us' | 'male_uk' | 'female_uk';
  text: string;
  pauseAfterMs?: number;
  linkedQuestionIds?: string[];
}

export type ListeningQuestion =
  | {
      id: string;
      number: number;
      type: 'mcq';
      prompt: string;
      options: [MCQOption, MCQOption, MCQOption, MCQOption];
      correctAnswer: ChoiceKey;
      evidenceSegmentId: string;
      explanationVi: string;
    }
  | {
      id: string;
      number: number;
      type: 'true_false';
      prompt: string;
      correctAnswer: 'True' | 'False';
      evidenceSegmentId: string;
      explanationVi: string;
    }
  | {
      id: string;
      number: number;
      type: 'fill_blank';
      prompt: string;
      acceptedAnswers: string[];
      maxWords: number;
      evidenceSegmentId: string;
      explanationVi: string;
    };

export interface Exercise4Listening {
  title: 'Listening';
  instruction: string;
  contextTitle: string;
  audioUrl?: string;
  defaultRate: number;
  maxExamPlays: number;
  transcriptSegments: TranscriptSegment[];
  questions: ListeningQuestion[];
}

export interface Exercise5TopicItem extends WritingPromptBlock {
  topicId: WritingTopicId;
  topicNumber: 1 | 2 | 3 | 4;
  topicTitle:
    | 'A family member'
    | 'Your best friend'
    | 'Your free time'
    | 'Your daily routine';
}

export interface Exercise5Writing {
  title: 'Writing';
  instruction: string;
  examModeSelection: 'user_choice' | WritingTopicId;
  topics: [
    Exercise5TopicItem,
    Exercise5TopicItem,
    Exercise5TopicItem,
    Exercise5TopicItem
  ];
}
```

### 6.2 Mẫu JSON Đề thi Chuẩn Trình độ A2 (`src/data/exams/sample-a2-01.json`)

```json
{
  "schemaVersion": "1.0",
  "id": "exam-a2-everyday-life-01",
  "title": "A2 Practice Test 01 — Everyday Life & Connections",
  "level": "A2",
  "topic": "Everyday Life, Friends & Habits",
  "estimatedMinutes": 55,
  "createdAt": "2026-12-24",
  "source": "bundled",
  "exercises": {
    "exercise1": {
      "title": "GRAMMAR, VOCABULARY",
      "instruction": "Choose the best answer (A, B, C, or D) to complete each sentence.",
      "items": [
        {
          "id": "ex1-q1",
          "number": 1,
          "prompt": "Lan usually _____ to school by bike, but today she is taking the bus.",
          "options": [
            { "key": "A", "text": "go" },
            { "key": "B", "text": "goes" },
            { "key": "C", "text": "went" },
            { "key": "D", "text": "is going" }
          ],
          "correctAnswer": "B",
          "skillTag": "grammar",
          "grammarPoint": "Present Simple vs Present Continuous",
          "explanationVi": "Trạng từ 'usually' diễn tả thói quen lặp đi lặp lại nên dùng thì hiện tại đơn. Chủ ngữ số ít 'Lan' chia động từ thành 'goes'.",
          "distractorNotes": {
            "D": "'is going' dùng cho hành động đang diễn ra ngay lúc nói, phù hợp với vế 'today' hơn là vế 'usually'."
          }
        },
        {
          "id": "ex1-q2",
          "number": 2,
          "prompt": "We _____ in this neighborhood since 2021.",
          "options": [
            { "key": "A", "text": "live" },
            { "key": "B", "text": "lived" },
            { "key": "C", "text": "have lived" },
            { "key": "D", "text": "are living" }
          ],
          "correctAnswer": "C",
          "skillTag": "grammar",
          "grammarPoint": "Present Perfect with since/for",
          "explanationVi": "Cấu trúc 'since + mốc thời gian' là dấu hiệu của thì hiện tại hoàn thành (have/has + V3/ed), chỉ hành động bắt đầu trong quá khứ và còn tiếp diễn.",
          "distractorNotes": {
            "B": "'lived' là quá khứ đơn, dùng khi hành động đã kết thúc hẳn."
          }
        },
        {
          "id": "ex1-q3",
          "number": 3,
          "prompt": "This jacket is _____ than the blue one I tried on earlier.",
          "options": [
            { "key": "A", "text": "comfortable" },
            { "key": "B", "text": "more comfortable" },
            { "key": "C", "text": "most comfortable" },
            { "key": "D", "text": "as comfortable" }
          ],
          "correctAnswer": "B",
          "skillTag": "grammar",
          "grammarPoint": "Comparatives",
          "explanationVi": "Có từ 'than' nên cần so sánh hơn. 'comfortable' là tính từ dài nên thêm 'more' phía trước."
        },
        {
          "id": "ex1-q4",
          "number": 4,
          "prompt": "My brother is very _____. He always helps our parents with the housework.",
          "options": [
            { "key": "A", "text": "lazy" },
            { "key": "B", "text": "helpful" },
            { "key": "C", "text": "noisy" },
            { "key": "D", "text": "careless" }
          ],
          "correctAnswer": "B",
          "skillTag": "vocabulary",
          "grammarPoint": "Personality Adjectives",
          "explanationVi": "Vế sau nói 'luôn giúp bố mẹ việc nhà' nên tính từ phù hợp nhất là 'helpful' (hay giúp đỡ)."
        },
        {
          "id": "ex1-q5",
          "number": 5,
          "prompt": "While I _____ dinner last night, my best friend called me.",
          "options": [
            { "key": "A", "text": "cook" },
            { "key": "B", "text": "cooked" },
            { "key": "C", "text": "was cooking" },
            { "key": "D", "text": "have cooked" }
          ],
          "correctAnswer": "C",
          "skillTag": "grammar",
          "grammarPoint": "Past Continuous + Past Simple",
          "explanationVi": "Hành động đang diễn ra trong quá khứ (đang nấu ăn) chia quá khứ tiếp diễn 'was cooking', hành động xen vào (bạn gọi) chia quá khứ đơn 'called'."
        },
        {
          "id": "ex1-q6",
          "number": 6,
          "prompt": "If it _____ tomorrow, we will stay at home and watch a movie.",
          "options": [
            { "key": "A", "text": "rains" },
            { "key": "B", "text": "rained" },
            { "key": "C", "text": "will rain" },
            { "key": "D", "text": "raining" }
          ],
          "correctAnswer": "A",
          "skillTag": "grammar",
          "grammarPoint": "First Conditional",
          "explanationVi": "Câu điều kiện loại 1: mệnh đề If chia hiện tại đơn ('rains'), mệnh đề chính dùng 'will + V nguyên mẫu'."
        },
        {
          "id": "ex1-q7",
          "number": 7,
          "prompt": "I am really interested _____ learning how to play the guitar.",
          "options": [
            { "key": "A", "text": "on" },
            { "key": "B", "text": "at" },
            { "key": "C", "text": "in" },
            { "key": "D", "text": "for" }
          ],
          "correctAnswer": "C",
          "skillTag": "vocabulary",
          "grammarPoint": "Adjective + Preposition",
          "explanationVi": "Cụm từ cố định là 'be interested in + V-ing / N' (hứng thú với việc gì)."
        },
        {
          "id": "ex1-q8",
          "number": 8,
          "prompt": "You _____ bring an umbrella; the weather forecast says it is going to rain.",
          "options": [
            { "key": "A", "text": "should" },
            { "key": "B", "text": "shouldn't" },
            { "key": "C", "text": "can't" },
            { "key": "D", "text": "don't have to" }
          ],
          "correctAnswer": "A",
          "skillTag": "grammar",
          "grammarPoint": "Modal Verbs (Advice)",
          "explanationVi": "'should' dùng để đưa ra lời khuyên nên làm gì (bạn nên mang theo ô vì trời sắp mưa)."
        },
        {
          "id": "ex1-q9",
          "number": 9,
          "prompt": "Don't forget to _____ the lights before you leave the room.",
          "options": [
            { "key": "A", "text": "turn on" },
            { "key": "B", "text": "turn off" },
            { "key": "C", "text": "put on" },
            { "key": "D", "text": "look after" }
          ],
          "correctAnswer": "B",
          "skillTag": "vocabulary",
          "grammarPoint": "Common Phrasal Verbs",
          "explanationVi": "'turn off' nghĩa là tắt (điện, thiết bị), phù hợp ngữ cảnh trước khi rời khỏi phòng."
        },
        {
          "id": "ex1-q10",
          "number": 10,
          "prompt": "There isn't _____ milk left in the fridge, so let's buy some.",
          "options": [
            { "key": "A", "text": "many" },
            { "key": "B", "text": "some" },
            { "key": "C", "text": "any" },
            { "key": "D", "text": "a few" }
          ],
          "correctAnswer": "C",
          "skillTag": "grammar",
          "grammarPoint": "Quantifiers (some/any/many)",
          "explanationVi": "Trong câu phủ định ('isn't') với danh từ không đếm được ('milk'), ta dùng 'any'."
        }
      ]
    },
    "exercise2": {
      "title": "READING",
      "part1": {
        "instruction": "Read the passage then answer the questions. Choose the best answer (A, B, C, D) for each question.",
        "passageTitle": "A Quiet Corner in the City",
        "paragraphs": [
          "Every Saturday morning, Minh walks fifteen minutes from his apartment to a small community library near the park. Unlike big shopping malls, the library is calm and bright, with wooden tables and large windows looking out at tall green trees.",
          "Minh started visiting the library last year when he wanted to improve his English reading skills. At first, he only borrowed short comic books and graded stories. Now, he reads travel magazines and practices new vocabulary in a small notebook.",
          "The library also hosts a free English speaking club at 9:30 a.m. on Sundays. Around twelve students and office workers join each week to talk about simple topics like hobbies, food, and weekend plans. Minh says the club helped him feel much less shy when speaking with strangers."
        ],
        "questions": [
          {
            "id": "ex2p1-q1",
            "number": 1,
            "prompt": "How does Minh usually get to the community library?",
            "options": [
              { "key": "A", "text": "By bus" },
              { "key": "B", "text": "On foot" },
              { "key": "C", "text": "By bike" },
              { "key": "D", "text": "By motorbike" }
            ],
            "correctAnswer": "B",
            "evidenceQuote": "Every Saturday morning, Minh walks fifteen minutes from his apartment to a small community library near the park.",
            "explanationVi": "'walks fifteen minutes' đồng nghĩa với 'on foot' (đi bộ)."
          },
          {
            "id": "ex2p1-q2",
            "number": 2,
            "prompt": "What did Minh borrow when he first started going to the library?",
            "options": [
              { "key": "A", "text": "Travel magazines" },
              { "key": "B", "text": "Grammar textbooks" },
              { "key": "C", "text": "Short comic books and graded stories" },
              { "key": "D", "text": "Daily newspapers" }
            ],
            "correctAnswer": "C",
            "evidenceQuote": "At first, he only borrowed short comic books and graded stories.",
            "explanationVi": "Đoạn 2 nêu rõ ban đầu ('At first') Minh chỉ mượn truyện tranh ngắn và truyện phân cấp ('short comic books and graded stories')."
          },
          {
            "id": "ex2p1-q3",
            "number": 3,
            "prompt": "When does the English speaking club meet?",
            "options": [
              { "key": "A", "text": "Saturday morning" },
              { "key": "B", "text": "Saturday evening" },
              { "key": "C", "text": "Sunday morning" },
              { "key": "D", "text": "Sunday afternoon" }
            ],
            "correctAnswer": "C",
            "evidenceQuote": "The library also hosts a free English speaking club at 9:30 a.m. on Sundays.",
            "explanationVi": "9:30 a.m. on Sundays là sáng Chủ nhật ('Sunday morning')."
          },
          {
            "id": "ex2p1-q4",
            "number": 4,
            "prompt": "How has the speaking club helped Minh?",
            "options": [
              { "key": "A", "text": "He became more confident talking to new people." },
              { "key": "B", "text": "He found a new office job." },
              { "key": "C", "text": "He learned how to write magazines." },
              { "key": "D", "text": "He moved closer to the park." }
            ],
            "correctAnswer": "A",
            "evidenceQuote": "Minh says the club helped him feel much less shy when speaking with strangers.",
            "explanationVi": "'feel much less shy when speaking with strangers' (bớt ngại hơn khi nói với người lạ) tương đương với tự tin hơn khi trò chuyện với người mới."
          }
        ]
      },
      "part2": {
        "instruction": "Read the passage and fill in each blank with one suitable word. Choose the best word for each space (A, B, C or D).",
        "passageTitle": "Simple Ways to Stay Active",
        "passageWithBlanks": "Staying healthy does not always mean going to an expensive gym. You can start [1] simple habits every day. For example, try taking the stairs [2] of the elevator when you go to class or work. Walking for twenty minutes after dinner is also a great way to [3] your mind and sleep better at night. If you get bored easily, invite a close friend to [4] you. Exercising together makes it much easier to keep your [5] for a long time.",
        "blanks": [
          {
            "id": "ex2p2-b1",
            "blankNumber": 1,
            "options": [
              { "key": "A", "text": "with" },
              { "key": "B", "text": "at" },
              { "key": "C", "text": "to" },
              { "key": "D", "text": "from" }
            ],
            "correctAnswer": "A",
            "explanationVi": "Cụm động từ 'start with + N' nghĩa là bắt đầu bằng điều gì đó."
          },
          {
            "id": "ex2p2-b2",
            "blankNumber": 2,
            "options": [
              { "key": "A", "text": "because" },
              { "key": "B", "text": "instead" },
              { "key": "C", "text": "front" },
              { "key": "D", "text": "next" }
            ],
            "correctAnswer": "B",
            "explanationVi": "Cụm cố định 'instead of' nghĩa là thay vì (đi cầu thang bộ thay vì thang máy)."
          },
          {
            "id": "ex2p2-b3",
            "blankNumber": 3,
            "options": [
              { "key": "A", "text": "worry" },
              { "key": "B", "text": "hurry" },
              { "key": "C", "text": "relax" },
              { "key": "D", "text": "forget" }
            ],
            "correctAnswer": "C",
            "explanationVi": "Cụm 'relax your mind' nghĩa là thư giãn đầu óc, hợp với ý ngủ ngon hơn vào buổi tối."
          },
          {
            "id": "ex2p2-b4",
            "blankNumber": 4,
            "options": [
              { "key": "A", "text": "join" },
              { "key": "B", "text": "listen" },
              { "key": "C", "text": "stay" },
              { "key": "D", "text": "give" }
            ],
            "correctAnswer": "A",
            "explanationVi": "'invite someone to join you' nghĩa là mời ai đó tham gia cùng bạn."
          },
          {
            "id": "ex2p2-b5",
            "blankNumber": 5,
            "options": [
              { "key": "A", "text": "ticket" },
              { "key": "B", "text": "routine" },
              { "key": "C", "text": "weather" },
              { "key": "D", "text": "kitchen" }
            ],
            "correctAnswer": "B",
            "explanationVi": "'keep your routine' nghĩa là duy trì thói quen sinh hoạt/tập luyện đều đặn."
          }
        ]
      }
    },
    "exercise3": {
      "title": "REWRITE & PARAGRAPH WRITING",
      "part1": {
        "instruction": "Rewrite the following sentences without changing their meaning.",
        "items": [
          {
            "id": "ex3p1-q1",
            "number": 1,
            "originalSentence": "Nam is taller than his younger brother.",
            "promptPrefix": "Nam's younger brother is",
            "prefillPrefix": true,
            "acceptedAnswers": [
              "Nam's younger brother is shorter than him",
              "Nam's younger brother is shorter than Nam",
              "Nam's younger brother is not as tall as him",
              "Nam's younger brother is not as tall as Nam",
              "Nam's younger brother isn't as tall as him",
              "Nam's younger brother isn't as tall as Nam"
            ],
            "grammarPoint": "Comparatives (shorter than / not as...as)",
            "explanationVi": "Chuyển đổi so sánh hơn bằng cách dùng tính từ trái nghĩa ('shorter than') hoặc so sánh không bằng ('is not as tall as')."
          },
          {
            "id": "ex3p1-q2",
            "number": 2,
            "originalSentence": "Why don't we go for a coffee after class?",
            "promptPrefix": "Let's",
            "prefillPrefix": true,
            "acceptedAnswers": [
              "Let's go for a coffee after class"
            ],
            "grammarPoint": "Making Suggestions",
            "explanationVi": "Cấu trúc gợi ý: 'Why don't we + V?' tương đương với 'Let's + V nguyên mẫu'."
          },
          {
            "id": "ex3p1-q3",
            "number": 3,
            "originalSentence": "The coffee is too hot for me to drink.",
            "promptPrefix": "The coffee isn't",
            "prefillPrefix": true,
            "acceptedAnswers": [
              "The coffee isn't cool enough for me to drink",
              "The coffee isn't cold enough for me to drink",
              "The coffee is not cool enough for me to drink",
              "The coffee is not cold enough for me to drink"
            ],
            "grammarPoint": "too + adj vs not + adj + enough",
            "explanationVi": "Chuyển 'too + tính từ' sang phủ định + tính từ trái nghĩa + 'enough' ('isn't cool enough for me to drink')."
          },
          {
            "id": "ex3p1-q4",
            "number": 4,
            "originalSentence": "She likes listening to music in the evening.",
            "promptPrefix": "She enjoys",
            "prefillPrefix": true,
            "acceptedAnswers": [
              "She enjoys listening to music in the evening"
            ],
            "grammarPoint": "Verbs of Liking (enjoy + V-ing)",
            "explanationVi": "'enjoy' có nghĩa tương đương 'like' và luôn đi kèm động từ thêm '-ing' ('listening')."
          }
        ]
      },
      "part2": {
        "instruction": "Write a short paragraph (80–120 words) about a place in your town where you like to relax.",
        "writingTask": {
          "id": "ex3p2-task",
          "prompt": "Write a paragraph (80–120 words) about a quiet or relaxing place in your town or city that you often visit.",
          "guidingQuestions": [
            "What is the place and where is it?",
            "How often do you go there and who do you go with?",
            "What do you usually do there?",
            "Why do you like this place?"
          ],
          "wordBank": [
            "peaceful",
            "nearby",
            "at the weekend",
            "grab a drink",
            "take a break",
            "fresh air",
            "feel relaxed",
            "because"
          ],
          "checklistVi": [
            "Đạt độ dài từ 80 đến 120 từ.",
            "Trả lời đủ vị trí, hoạt động và lý do yêu thích.",
            "Dùng đúng thì hiện tại đơn cho thói quen.",
            "Có ít nhất 2 từ nối (and, but, because, so, also)."
          ],
          "rubric": {
            "minWords": 80,
            "maxWords": 120,
            "criteriaWeights": {
              "taskAchievement": 2.5,
              "coherence": 2.5,
              "vocabulary": 2.5,
              "grammar": 2.5
            }
          },
          "sampleAnswer": "My favorite place to relax is a small coffee shop near Hoan Kiem Lake. It is only ten minutes from my place, so I usually go there on Sunday mornings with my close friend. The shop has warm lights, quiet music, and a lovely balcony with lots of green plants. When I am there, I like drinking iced milk coffee, reading a short book, and talking about our week. I really love this cafe because it feels peaceful and helps me take a break from my busy study schedule.",
          "sampleNotesVi": "Đoạn văn dài 92 từ, dùng thì hiện tại đơn nhất quán, câu rõ ý và sử dụng tự nhiên các từ nối 'so', 'when', 'because'."
        }
      }
    },
    "exercise4": {
      "title": "Listening",
      "instruction": "Listen to a conversation between Anna and David about their weekend plans. Answer the questions below.",
      "contextTitle": "Weekend Plans at the Park",
      "defaultRate": 1.0,
      "maxExamPlays": 2,
      "transcriptSegments": [
        {
          "id": "seg-1",
          "speaker": "Anna",
          "voiceHint": "female_uk",
          "text": "Hi David! Do you have any plans for this Saturday?",
          "pauseAfterMs": 450
        },
        {
          "id": "seg-2",
          "speaker": "David",
          "voiceHint": "male_us",
          "text": "Hey Anna. I wanted to play badminton in the morning, but my partner is visiting his parents. Why do you ask?",
          "pauseAfterMs": 500,
          "linkedQuestionIds": ["ex4-q1"]
        },
        {
          "id": "seg-3",
          "speaker": "Anna",
          "voiceHint": "female_uk",
          "text": "Some classmates and I are going to have a picnic at Central Park. We plan to meet near the main gate at 8:30.",
          "pauseAfterMs": 500,
          "linkedQuestionIds": ["ex4-q2", "ex4-q4"]
        },
        {
          "id": "seg-4",
          "speaker": "David",
          "voiceHint": "male_us",
          "text": "That sounds great! Should I bring any food or drinks?",
          "pauseAfterMs": 450
        },
        {
          "id": "seg-5",
          "speaker": "Anna",
          "voiceHint": "female_uk",
          "text": "We already have sandwiches and water, so could you bring some fresh fruit? Apples or bananas would be perfect.",
          "pauseAfterMs": 500,
          "linkedQuestionIds": ["ex4-q3"]
        },
        {
          "id": "seg-6",
          "speaker": "David",
          "voiceHint": "male_us",
          "text": "Sure, no problem. See you at 8:30 on Saturday!",
          "pauseAfterMs": 300
        }
      ],
      "questions": [
        {
          "id": "ex4-q1",
          "number": 1,
          "type": "mcq",
          "prompt": "Why can't David play badminton on Saturday morning?",
          "options": [
            { "key": "A", "text": "He has to study for a test." },
            { "key": "B", "text": "His partner is visiting his parents." },
            { "key": "C", "text": "He lost his badminton racket." },
            { "key": "D", "text": "The weather will be rainy." }
          ],
          "correctAnswer": "B",
          "evidenceSegmentId": "seg-2",
          "explanationVi": "David nói rõ: 'my partner is visiting his parents' (bạn đánh cầu của anh ấy về thăm bố mẹ)."
        },
        {
          "id": "ex4-q2",
          "number": 2,
          "type": "mcq",
          "prompt": "Where are Anna and her classmates going to meet?",
          "options": [
            { "key": "A", "text": "At a coffee shop" },
            { "key": "B", "text": "Inside the school" },
            { "key": "C", "text": "Near the main gate of Central Park" },
            { "key": "D", "text": "At David's house" }
          ],
          "correctAnswer": "C",
          "evidenceSegmentId": "seg-3",
          "explanationVi": "Anna nói: 'We plan to meet near the main gate at 8:30' (gần cổng chính Công viên Trung tâm)."
        },
        {
          "id": "ex4-q3",
          "number": 3,
          "type": "true_false",
          "prompt": "Anna asks David to bring sandwiches and water.",
          "correctAnswer": "False",
          "evidenceSegmentId": "seg-5",
          "explanationVi": "Sai (False). Nhóm Anna đã có sẵn bánh mì kẹp và nước ('already have sandwiches and water'), cô ấy nhờ David mang trái cây tươi ('fresh fruit')."
        },
        {
          "id": "ex4-q4",
          "number": 4,
          "type": "fill_blank",
          "prompt": "They are going to meet at _____ on Saturday morning.",
          "acceptedAnswers": ["8:30", "8.30", "eight thirty", "half past eight"],
          "maxWords": 3,
          "evidenceSegmentId": "seg-3",
          "explanationVi": "Cả Anna (đoạn 3) và David (đoạn 6) đều nhắc mốc giờ hẹn là '8:30'."
        }
      ]
    },
    "exercise5": {
      "title": "Writing",
      "instruction": "Choose ONE of the following four topics and write a paragraph of 80–120 words.",
      "examModeSelection": "user_choice",
      "topics": [
        {
          "id": "ex5-t1",
          "topicId": "family_member",
          "topicNumber": 1,
          "topicTitle": "A family member",
          "prompt": "Write a paragraph (80–120 words) about a family member you admire or feel close to.",
          "guidingQuestions": [
            "Who is this family member and how old are they?",
            "What do they look like and what is their personality?",
            "What do they do every day or in their free time?",
            "Why do you love or admire them?"
          ],
          "wordBank": ["hard-working", "caring", "patient", "spend time together", "give advice", "support", "cook delicious meals", "proud of"],
          "checklistVi": [
            "Giới thiệu rõ người thân đó là ai.",
            "Mô tả ít nhất 2 nét tính cách kèm ví dụ cụ thể.",
            "Đạt 80–120 từ, kiểm tra chia động từ ngôi thứ 3 số ít (he/she + V-s/es)."
          ],
          "rubric": {
            "minWords": 80,
            "maxWords": 120,
            "criteriaWeights": { "taskAchievement": 2.5, "coherence": 2.5, "vocabulary": 2.5, "grammar": 2.5 }
          },
          "sampleAnswer": "The family member I admire most is my mother. She is forty-seven years old and works as an accountant. Although her job is quite busy, she is always warm, patient, and caring toward everyone in our family. Every evening, she cooks healthy meals and asks me about my studies. Whenever I feel stressed or face a difficult problem, she listens carefully and gives me helpful advice. On Sundays, we often go to the market together and talk about our plans for the week. I love my mother very much because she always supports me and teaches me how to stay strong."
        },
        {
          "id": "ex5-t2",
          "topicId": "best_friend",
          "topicNumber": 2,
          "topicTitle": "Your best friend",
          "prompt": "Write a paragraph (80–120 words) about your best friend.",
          "guidingQuestions": [
            "What is your best friend's name and how did you meet?",
            "What are they like?",
            "What activities do you enjoy doing together?",
            "Why are they a special friend to you?"
          ],
          "wordBank": ["get along well", "sense of humor", "reliable", "share the same hobby", "hang out", "cheer me up", "since high school", "trust"],
          "checklistVi": [
            "Nêu cách quen biết (có thể dùng quá khứ đơn).",
            "Mô tả tính cách và hoạt động chung.",
            "Đạt 80–120 từ và dùng từ nối mượt mà."
          ],
          "rubric": {
            "minWords": 80,
            "maxWords": 120,
            "criteriaWeights": { "taskAchievement": 2.5, "coherence": 2.5, "vocabulary": 2.5, "grammar": 2.5 }
          },
          "sampleAnswer": "My best friend is Tuan, and we have known each other since high school. We met in the same classroom and quickly became close because we shared the same love for football and video games. Tuan is tall, friendly, and has a great sense of humor, so he always makes everyone laugh. Even though we are busy now, we still hang out on weekends to grab coffee or watch movies together. What I appreciate most about Tuan is that he is honest and reliable. Whenever I feel down, he is the first person to cheer me up."
        },
        {
          "id": "ex5-t3",
          "topicId": "free_time",
          "topicNumber": 3,
          "topicTitle": "Your free time",
          "prompt": "Write a paragraph (80–120 words) about what you usually do in your free time.",
          "guidingQuestions": [
            "When do you usually have free time?",
            "What are your favorite indoor and outdoor hobbies?",
            "Who do you spend your free time with?",
            "How do these activities make you feel?"
          ],
          "wordBank": ["in my spare time", "unwind", "listen to podcasts", "go for a walk", "play games", "recharge", "once or twice a week", "enjoy"],
          "checklistVi": [
            "Nêu rõ thời điểm rảnh và ít nhất 2 hoạt động yêu thích.",
            "Dùng đúng cấu trúc like/enjoy/love + V-ing.",
            "Đạt 80–120 từ."
          ],
          "rubric": {
            "minWords": 80,
            "maxWords": 120,
            "criteriaWeights": { "taskAchievement": 2.5, "coherence": 2.5, "vocabulary": 2.5, "grammar": 2.5 }
          },
          "sampleAnswer": "In my free time, I enjoy doing simple activities that help me relax after a long week of studying. On weekday evenings, I usually spend about thirty minutes listening to English podcasts or playing mobile games to unwind. When the weekend comes, I prefer going outside. I often meet my friends at a local cafe or go for a walk in the park to get some fresh air. Sometimes, I also watch movies at the cinema if there is an interesting new film. These hobbies are important to me because they reduce stress and help me recharge my energy."
        },
        {
          "id": "ex5-t4",
          "topicId": "daily_routine",
          "topicNumber": 4,
          "topicTitle": "Your daily routine",
          "prompt": "Write a paragraph (80–120 words) describing your typical daily routine.",
          "guidingQuestions": [
            "What time do you wake up and what do you do in the morning?",
            "What are your main activities in the afternoon?",
            "How do you spend your evening?",
            "What time do you go to bed?"
          ],
          "wordBank": ["wake up", "have breakfast", "attend classes", "take a short nap", "work out", "review lessons", "before going to bed", "regularly"],
          "checklistVi": [
            "Trình bày theo trình tự thời gian (Sáng → Chiều → Tối).",
            "Dùng trạng từ tần suất (usually, often, always) và mốc giờ chính xác (at 6:00 a.m.).",
            "Đạt 80–120 từ."
          ],
          "rubric": {
            "minWords": 80,
            "maxWords": 120,
            "criteriaWeights": { "taskAchievement": 2.5, "coherence": 2.5, "vocabulary": 2.5, "grammar": 2.5 }
          },
          "sampleAnswer": "I follow a fairly regular daily routine from Monday to Friday. I usually wake up at 6:00 a.m., do ten minutes of stretching, and have a quick breakfast. From 7:30 a.m. to 11:30 a.m., I attend classes and take notes carefully. After lunch, I take a short nap so I can stay focused in the afternoon. Around 5:00 p.m., I exercise for forty minutes before taking a shower and having dinner. In the evening, I review my lessons and practice English vocabulary for thirty minutes. Finally, I turn off my phone and go to bed at 10:30 p.m."
        }
      ]
    }
  }
}
```

---

## 7. Lưu trữ Cục bộ, Quản lý Đề thi & Backup

### 7.1 Phân tầng Lưu trữ (`localStorage` vs `IndexedDB`)
* **`localStorage` (Key prefix: `enprep_v1_`):** Chỉ lưu cấu hình nhẹ, đọc đồng bộ ngay lúc khởi động để tránh nhấp nháy giao diện (FOUC):
  * `enprep_v1_settings`: `{ schemaVersion: 1, theme, fontSize, ai: { apiKey, modelName, proxyUrl }, tts: { voiceURI, defaultRate } }`.
  * `enprep_v1_streak`: `{ lastStudyDate: "YYYY-MM-DD", currentStreak: number, longestStreak: number }`.
* **`IndexedDB` (Database name: `enprep_db`, `version: 1`, quản lý qua `idb`):**
  1. `custom_exams` (`keyPath: 'id'`): Lưu các `ExamPackage` người dùng tự Import.
  2. `draft_sessions` (`keyPath: 'sessionKey'`): Lưu bản nháp phiên thi đang làm dở (`sessionKey = examId + ':' + mode`).
  3. `attempts` (`keyPath: 'attemptId'`, index `examId`, `submittedAt`): Lưu lịch sử các bài đã nộp, điểm số, bài viết và kết quả AI chấm.
  4. `error_bank` (`keyPath: 'errorKey'`, index `skillTag`, `level`, `status`): Lưu câu sai để ôn lại (`errorKey = examId + ':' + questionId`).
  5. `ai_cache` (`keyPath: 'cacheKey'`, index `createdAt`): Lưu cache phản hồi AI. Tự động dọn mục cũ hơn 30 ngày hoặc khi vượt quá 300 bản ghi (LRU cleanup).

### 7.2 Versioning & Migration
* Mọi bản ghi cấu hình và file backup đều có trường `schemaVersion`.
* Khi nâng cấp phiên bản ứng dụng làm thay đổi cấu trúc dữ liệu, `src/services/storage/migrations.ts` tự động chạy hàm nâng cấp tuần tự (`v1 -> v2`) trước khi mount React App; nếu lỗi đọc JSON cục bộ, tự tạo bản sao dự phòng sang key lỗi và khôi phục mặc định thay vì treo trắng màn hình.

### 7.3 Cơ chế Autosave & Chống mất bài trên Android
* **Trắc nghiệm (Ex 1, 2, 4):** Ghi ngay vào `draft_sessions` sau mỗi lần chọn đáp án.
* **Tự luận (Ex 3.1, 3.2, 5):** Debounce `500ms` sau khi ngừng gõ; đồng thời lắng nghe `visibilitychange` và `pagehide` để ép lưu tức thì khi người dùng chuyển ứng dụng hoặc khóa màn hình điện thoại.

### 7.4 Import Đề thi JSON & Backup / Restore Tiến độ
* **Import Đề thi:**
  * Hỗ trợ 2 cách: chọn file `.json` từ bộ nhớ điện thoại (`<input type="file" accept=".json">`) hoặc dán trực tiếp chuỗi JSON vào ô văn bản.
  * Chạy `ExamPackageSchema.safeParse(data)` (Zod): kiểm tra bắt buộc `exercise1.items.length === 10`, đủ `exercise2.part1` & `part2`, `exercise3.part1` & `part2`, `exercise4.transcriptSegments.length > 0`, `exercise5.topics.length === 4`.
  * Nếu sai định dạng → hiển thị danh sách lỗi cụ thể theo đường dẫn trường (ví dụ: *"exercise1.items: Cần đúng 10 câu hỏi, hiện có 8"*). Nếu trùng `id` đề đã có → hỏi người dùng chọn `Ghi đè` hoặc `Lưu thành bản mới`.
* **Export / Import Backup Tiến độ:**
  * Xuất 1 file `enprep-backup-YYYY-MM-DD.json` gồm `custom_exams`, `attempts`, `error_bank`, `streak` (và cài đặt giao diện).
  * **Quy tắc bảo mật bắt buộc:** Tuyệt đối **KHÔNG** xuất `apiKey` vào file backup để tránh người dùng vô tình chia sẻ file backup làm lộ key.

---

## 8. Logic Chấm điểm, Sổ tay Lỗi sai (Error Bank) & Thống kê

### 8.1 Công thức Tính điểm Minh bạch (Thang điểm 10)
Tách biệt hoàn toàn **Điểm Khách quan (Tự động 100%)** và **Điểm Tự luận (AI chấm)** để người học không bị mất điểm oan khi học offline:

1. **Khối Khách quan (Auto-Graded — quy đổi thang 10):**
   * Gồm: `Ex 1` (10 câu) + `Ex 2.1` + `Ex 2.2` + `Ex 4` + các câu `exact_match` ở `Ex 3.1`.
   * Công thức:
     $$\text{ObjectiveScore} = \frac{\text{Số câu đúng tự động}}{\text{Tổng số câu khách quan}} \times 10$$
   * Hiển thị kèm tỷ lệ phần trăm từng phần (ví dụ: `Ex 1: 8/10`, `Ex 2: 7/9`, `Ex 4: 4/4`).
2. **Khối Tự luận (AI-Graded — quy đổi thang 10):**
   * `Ex 3.1` (cập nhật lại điểm khi AI chấm `valid_paraphrase = 1.0`, `minor_error = 0.5`, `incorrect = 0`).
   * `Ex 3.2` (Paragraph writing): thang 10 theo 4 tiêu chí Rubric (2.5 × 4).
   * `Ex 5` (Writing): thang 10 theo 4 tiêu chí Rubric (2.5 × 4).
   * Nếu chưa bấm AI chấm → hiển thị nhãn `Chưa chấm AI` (không gán điểm 0 gây hiểu nhầm).
3. **Điểm Tổng hợp Toàn đề (Combined Score — chỉ tính khi đã chấm đủ cả 2 khối):**
   $$\text{TotalScore} = 0.6 \times \text{ObjectiveScore} + 0.4 \times \text{SubjectiveAverageScore}$$
   *(Làm tròn 1 chữ số thập phân, ví dụ `7.8 / 10`).*

### 8.2 Sổ tay Câu sai (Error Bank)
* **Tự động thu thập:** Sau mỗi lần nộp bài (Exam Mode) hoặc kiểm tra sai (Practice Mode), mọi câu sai ở Ex 1, Ex 2, Ex 3.1, Ex 4 tự động lưu vào `error_bank` kèm: `examId`, `level`, `skillTag` (`grammar` | `vocabulary` | `reading` | `cloze` | `rewrite` | `listening`), `grammarPoint`, `userWrongAnswer`, `correctAnswer`, `wrongCount`, `lastWrongAt`, `status` (`new` | `reviewing` | `mastered`).
* **Chế độ Ôn tập nhanh (Quick Retry):**
  * Người dùng lọc theo kỹ năng hoặc trình độ → bấm **Luyện lại 10 câu sai gần nhất**.
  * Khi làm đúng lại 1 câu trong chế độ ôn tập: nếu đang là `new` → chuyển `reviewing`; nếu đang là `reviewing` → chuyển `mastered` (ẩn khỏi danh sách cần ôn nhưng vẫn xem lại được).

### 8.3 Thống kê & Biểu đồ Tiến bộ (Nhẹ, Không Thư viện Chart)
* Vẽ trực tiếp bằng **SVG thuần + Tailwind CSS** (0 KB thư viện ngoài):
  * **Biểu đồ cột ngang (Horizontal Bar):** Tỷ lệ đúng trung bình theo 6 kỹ năng (Grammar, Vocab, Reading, Cloze, Rewrite, Listening) giúp nhận diện ngay điểm yếu.
  * **Biểu đồ đường mini (Sparkline SVG):** Điểm số của 10 lần làm đề gần nhất.
  * **Chuỗi ngày học (Streak):** Tăng +1 mỗi ngày có ít nhất 1 lần nộp bài hoặc hoàn thành 1 phiên luyện tập.

---

## 9. Yêu cầu Phi chức năng

### 9.1 Hiệu năng & Tối ưu Di động (Android)
* **Kích thước gói tải đầu (Initial Bundle):** JS nén gzip mục tiêu `< 150 KB` (nhờ lazy-load từng màn hình và lazy-load từng bộ đề JSON qua dynamic `import()`).
* **Thời gian tương tác (TTI):** `< 1.5s` trên mạng 4G và `< 0.5s` khi mở offline từ PWA cache.
* **Tiết kiệm pin:** Không chạy polling nền; đồng hồ đếm ngược dừng interval khi không ở Exam Mode; tắt animation nặng khi không cần thiết.

### 9.2 Khả năng Tiếp cận (Accessibility)
* Tỷ lệ tương phản màu đạt chuẩn WCAG AA (`>= 4.5:1`) cho cả Dark Mode và Light Mode.
* Vùng chạm tối thiểu `44×44 px` cho tất cả nút chọn đáp án, nút audio, nút đóng Drawer.
* Đầy đủ `aria-label`, `aria-live="polite"` cho thông báo kết quả chấm bài và trạng thái AI đang tải.
* Tôn trọng `prefers-reduced-motion: reduce` của hệ điều hành.

### 9.3 Bảo mật & Quyền riêng tư
* **Chống XSS tuyệt đối:** Không bao giờ dùng `dangerouslySetInnerHTML` với dữ liệu thô từ AI hoặc file JSON import. Mọi định dạng đậm/nghiêng hoặc highlight diff/lỗi phải render bằng React components từ dữ liệu có cấu trúc (mảng token/segment).
* **An toàn API Key:** Hiển thị ghi chú minh bạch trong màn hình Cài đặt: *"API Key chỉ được lưu cục bộ trên trình duyệt của thiết bị này và chỉ gửi trực tiếp tới máy chủ AI bạn chọn. Không dùng trên thiết bị công cộng."*
* **Quyền riêng tư:** Không gắn Google Analytics, không tracker bên thứ ba, không thu thập dữ liệu học tập về server ngoài.

---

## 10. Cấu trúc Thư mục Dự án & Quy ước Code

```text
english-practice-a1-b1/
├── public/
│   ├── icons/                  # PWA icons (192x192, 512x512, maskable)
│   └── favicon.svg
├── src/
│   ├── main.tsx
│   ├── App.tsx                 # HashRouter + ThemeProvider + PWA Update Prompt
│   ├── index.css               # Tailwind v4 + CSS variables Dark/Light
│   ├── types/
│   │   ├── exam.ts             # ExamPackage & Exercise 1..5 interfaces
│   │   ├── session.ts          # Attempt, DraftSession, ErrorBankItem
│   │   └── ai.ts               # AI Request/Response types
│   ├── schemas/
│   │   ├── examSchema.ts       # Zod schema validate ExamPackage import
│   │   └── aiResponseSchema.ts # Zod schema validate AI JSON outputs
│   ├── data/
│   │   ├── index.ts            # Registry + lazy loader cho đề built-in
│   │   └── exams/
│   │       ├── sample-a1-01.json
│   │       ├── sample-a2-01.json
│   │       └── sample-b1-01.json
│   ├── stores/
│   │   ├── useSettingsStore.ts
│   │   ├── useExamLibraryStore.ts
│   │   ├── useSessionStore.ts
│   │   └── useErrorBankStore.ts
│   ├── services/
│   │   ├── ai/
│   │   │   ├── aiClient.ts         # Fetch + Timeout + Retry + AbortController
│   │   │   ├── promptBuilders.ts   # Templates A..E
│   │   │   ├── resilientParser.ts  # Bóc JSON + Zod fallback
│   │   │   └── offlineFallback.ts  # Heuristic Writing & Offline Explainer
│   │   ├── audio/
│   │   │   ├── ttsEngine.ts        # Web Speech API + multi-voice + visibility guard
│   │   │   └── dualAudioPlayer.ts  # Ưu tiên audioUrl -> fallback TTS
│   │   └── storage/
│   │       ├── db.ts               # IndexedDB wrapper (idb)
│   │       ├── migrations.ts
│   │       └── backupService.ts    # Export/Import JSON an toàn (loại bỏ apiKey)
│   ├── utils/
│   │   ├── scoring/
│   │   │   ├── normalizeSentence.ts # Chuẩn hóa chuỗi & bảng viết tắt Ex 3.1
│   │   │   ├── wordDiff.ts          # Levenshtein word-level diff xanh/đỏ
│   │   │   ├── wordCounter.ts       # Đếm từ chuẩn Ex 3.2 & Ex 5
│   │   │   └── scoreCalculator.ts   # Tính điểm khách quan, tự luận, tổng hợp
│   │   └── hash.ts                  # Tạo cacheKey cho ai_cache
│   ├── components/
│   │   ├── layout/             # AppShell, BottomNav, StickyExamBar
│   │   ├── common/             # Button, Card, BottomSheet, Badge, Toast
│   │   ├── charts/             # SkillBarChart.tsx, ScoreSparkline.tsx (SVG thuần)
│   │   └── ai/                 # AITutorDrawer.tsx, InlineErrorText.tsx, FollowUpBox.tsx
│   └── features/
│       ├── home/               # HomePage.tsx
│       ├── exams/              # ExamLibraryPage.tsx, ImportExamModal.tsx
│       ├── workspace/
│       │   ├── ExamWorkspacePage.tsx
│       │   ├── QuestionPaletteSheet.tsx
│       │   ├── Exercise1View.tsx
│       │   ├── Exercise2View.tsx
│       │   ├── Exercise3View.tsx
│       │   ├── Exercise4View.tsx
│       │   └── Exercise5View.tsx
│       ├── writingHub/         # WritingHubPage.tsx (4 chủ đề Ex 5)
│       ├── result/             # ResultPage.tsx
│       ├── errorBank/          # ErrorBankPage.tsx, QuickRetryModal.tsx
│       └── settings/           # SettingsPage.tsx
├── SPEC.md
├── index.html
├── package.json
├── tsconfig.json               # strict: true
└── vite.config.ts              # Vite + Tailwind + vite-plugin-pwa
```

### Quy ước Code
* TypeScript `strict: true`, cấm dùng `any` (dùng `unknown` + Zod/type guard).
* Mọi hàm chấm điểm, chuẩn hóa chuỗi, đếm từ và parser JSON phải viết dưới dạng pure functions trong `utils/` hoặc `services/` để dễ viết unit test.
* Component UI không gọi `fetch` hay `IndexedDB` trực tiếp — luôn đi qua `stores/` hoặc `services/`.

---

## 11. Lộ trình Triển khai theo Milestone & Acceptance Criteria

### Phân định Phạm vi: MVP (Bắt buộc) vs Phase 2 (Mở rộng sau)
* **MVP (Milestone 1 → 4):** Chạy đầy đủ 5 Exercise đúng form, 3 đề mẫu (A1, A2, B1), Exam Mode & Practice Mode, Dual Audio (TTS đa giọng), Chấm tự động + Fallback Offline, AI Tutor & Grader (BYOK + Cache), Writing Hub 4 chủ đề Ex 5, Error Bank, Import JSON, PWA Offline, Dark/Light Mode.
* **Phase 2 (Mở rộng sau):** Proxy mẫu Cloudflare Workers có rate-limit để chia sẻ công khai không cần nhập key; đồng bộ đám mây tùy chọn; ghi âm luyện nói (Speaking); chia sẻ thẻ kết quả dạng ảnh.

### Lộ trình 5 Milestone

| Milestone | Phạm vi triển khai | Tiêu chí Nghiệm thu (Acceptance Criteria) |
|---|---|---|
| **M1 — Nền tảng, Schema & App Shell** | Khởi tạo Vite + React + TS + Tailwind + PWA; định nghĩa `types/`, `schemas/`, `db.ts`, `useSettingsStore`, 3 đề mẫu JSON (`A1`, `A2`, `B1`), layout Mobile-first Dark/Light Mode và Trang chủ. | Build tĩnh chạy sạch không lỗi TS; mở trên màn hình dọc `390×844` không tràn ngang; chuyển Dark/Light lưu sau khi reload; Zod validate đúng cả 3 đề mẫu. |
| **M2 — Hoàn thiện 5 Exercise & Exam Workspace** | Xây dựng `ExamWorkspacePage`, `QuestionPaletteSheet`, autosave `draft_sessions`, `Exercise1View` → `Exercise5View`, `dualAudioPlayer` (TTS đa giọng + visibility guard) và `WritingHubPage` (4 chủ đề Ex 5). | Làm trọn 1 đề A2 từ Ex 1 đến Ex 5; chuyển tab Ex 2 mượt giữa Split & Tab; điền chỗ trống Ex 2.2 hiện chữ ngay trong đoạn văn; khóa màn hình giữa lúc nghe Ex 4 tự tạm dừng không trôi lượt; reload trang khôi phục nguyên bản nháp. |
| **M3 — Chấm điểm, Fallback Offline, Error Bank & Import JSON** | Xây dựng `normalizeSentence`, `wordDiff`, `scoreCalculator`, `offlineFallback`, `ResultPage`, `ErrorBankPage`, `ImportExamModal` và `backupService`. | Tắt mạng hoàn toàn vẫn nộp bài, xem điểm khách quan, xem bằng chứng `evidenceQuote`, xem diff Ex 3.1, chạy kiểm tra Heuristic cho Ex 3.2/5, gom câu sai vào Error Bank và import được 1 file JSON đề mới hợp lệ (từ chối file sai schema với thông báo rõ). |
| **M4 — AI Tutor & Grader Engine (BYOK)** | Xây dựng `aiClient`, `promptBuilders` (Templates A–E), `resilientParser`, `ai_cache`, `AITutorDrawer` (Rubric 4 tiêu chí, gạch chân lỗi tương tác, 2 bản sửa, follow-up tối đa 2 lượt) và màn hình `SettingsPage`. | Nhập API Key + Model Name test kết nối thành công; chấm được Ex 3.1 (nhận diện `valid_paraphrase`), chấm Ex 3.2/5 đủ Rubric + 2 bản sửa; gọi lại cùng câu trả về tức thì từ `ai_cache`; xử lý êm các lỗi `401`, `404`, `429`, timeout và JSON lỗi. |
| **M5 — Đánh bóng, Kiểm thử Edge Cases & Deploy** | Tối ưu bundle (lazy-load), kiểm thử toàn bộ danh sách Test Cases dưới đây, kiểm tra PWA Lighthouse trên Android Chrome, cấu hình GitHub Actions deploy tĩnh lên GitHub Pages / Cloudflare Pages. | Cài được PWA ra màn hình chính Android; mở lại khi bật Chế độ máy bay vẫn học trọn vẹn; pass 100% test cases trọng yếu. |

### Danh sách Test Cases Trọng yếu (Bắt buộc kiểm chứng)
1. **Mất mạng giữa chừng:** Đang mở AI Tutor thì tắt Wi-Fi/4G → hiện thông báo ngoại tuyến rõ ràng và chuyển ngay sang lời giải Offline, không treo spinner vô hạn.
2. **Xoay màn hình & Bàn phím ảo Android:** Mở bàn phím gõ ở Ex 3.1 / Ex 3.2 / Ex 5 không làm che mất nút lưu/đếm từ; xoay ngang/dọc không mất dữ liệu đang nhập.
3. **TTS thiếu giọng tiếng Anh:** Giả lập `speechSynthesis.getVoices()` trả về `[]` → hiện cảnh báo và mở nút xem Transcript thay thế.
4. **AI trả JSON lỗi:** Giả lập AI trả text kèm ```` ```json ... ``` ```` hoặc thiếu trường tùy chọn → `resilientParser` vẫn bóc tách và hiển thị ổn định.
5. **Bài viết rỗng / quá dài:** Bấm chấm AI khi chưa nhập chữ → chặn gọi API và báo nhắc; nhập quá `2.500` ký tự → cảnh báo trước khi gửi.
6. **Import JSON sai form:** Nạp file JSON chỉ có 9 câu ở Ex 1 hoặc thiếu chủ đề ở Ex 5 → chặn lưu và chỉ rõ lỗi.
7. **Backup không lộ API Key:** Xuất file backup và kiểm tra nội dung file tuyệt đối không chứa chuỗi `apiKey`.

---

## 12. Các Quyết định Mặc định & Điểm mở

Để AI coding agent có thể bắt tay vào triển khai ngay mà không cần dừng lại hỏi xác nhận, toàn bộ các quyết định mặc định được chốt như sau:

1. **Tech Stack:** Chốt **Vite 6 + React 19 + TypeScript (`strict`) + Tailwind CSS v4 + Zustand + Zod + `idb` + `vite-plugin-pwa`** (không dùng Vanilla JS thuần để đảm bảo kiểm soát chặt schema 5 Exercise và AI JSON).
2. **Routing:** Chốt **`HashRouter`** để chạy ổn định trên cả GitHub Pages (subpath) lẫn Cloudflare Pages mà không cần cấu hình server rewrite.
3. **Thang điểm:** Chốt **thang điểm 10** (phù hợp thói quen người học Việt Nam), tách rõ *Điểm Khách quan (60%)* và *Điểm Tự luận AI (40%)*.
4. **Số lượng câu mặc định cho đề mới:**
   * Ex 1: **Bắt buộc đúng 10 câu**.
   * Ex 2.1: 4 câu (A1) / 5 câu (A2, B1).
   * Ex 2.2: 5 chỗ trống (A1, A2) / 6–8 chỗ trống (B1).
   * Ex 3.1: 4 câu (A1) / 5 câu (A2, B1).
   * Ex 4: 4–6 câu (A1, A2) / 6–8 câu (B1).
   * Ex 5: **Bắt buộc đủ 4 chủ đề cố định** (`A family member`, `Your best friend`, `Your free time`, `Your daily routine`).
5. **Chính sách AI mặc định:**
   * Không hardcode `apiKey` và không hardcode cứng `modelName` trong code logic; màn hình Cài đặt cho phép người dùng tự điền `modelName` (chỉ hiển thị placeholder gợi ý).
   * Timeout `30 giây`, tối đa `1 lần retry` với lỗi `5xx`/mạng, tối đa `2 lượt follow-up` mỗi câu, cache phản hồi AI cục bộ `30 ngày`.
6. **Điểm mở cho tương lai:** Kiến trúc `aiClient.ts` tách riêng lớp adapter giúp sau này dễ dàng bổ sung thêm nhà cung cấp tương thích OpenAI API hoặc Cloudflare Workers Proxy mà không phải sửa bất kỳ component giao diện nào.