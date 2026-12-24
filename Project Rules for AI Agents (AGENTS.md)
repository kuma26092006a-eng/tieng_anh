# AGENTS.md — Quy tắc Dự án: Web Luyện Đề Tiếng Anh A1–B1

Tệp này quy định các nguyên tắc bắt buộc đối với mọi AI coding agent và lập trình viên khi làm việc trên repository này. **Mọi quyết định kiến trúc và nghiệp vụ phải tuân thủ `SPEC.md` là nguồn chân lý duy nhất (Single Source of Truth).**

---

## 1. Tech Stack & Ràng buộc Bắt buộc
* **Stack duy nhất:** `Vite 6` + `React 19` + `TypeScript (strict: true)` + `Tailwind CSS v4` + `react-router-dom (HashRouter)` + `Zustand` + `Zod` + `idb` + `lucide-react` + `vite-plugin-pwa`.
* **Không tự ý thêm thư viện nặng:** Không cài thư viện chart (dùng SVG/CSS thuần), không cài UI framework cồng kềnh (MUI, AntD), không thêm backend server hoặc database trả phí.
* **Routing:** Luôn dùng `HashRouter` để tương thích 100% với GitHub Pages subpath và Cloudflare Pages.
* **Deploy tĩnh & Offline-first:** Ứng dụng phải chạy hoàn chỉnh ở chế độ offline sau khi cache PWA; không phụ thuộc API server bắt buộc.

---

## 2. Quy tắc Nghiệp vụ Đề thi (KHÔNG ĐƯỢC THAY ĐỔI FORM)
Mọi bộ đề (`ExamPackage`) và giao diện làm bài phải giữ nguyên cấu trúc 5 Exercise:
1. **Exercise 1 (`GRAMMAR, VOCABULARY`):** Bắt buộc đúng **10 câu trắc nghiệm** A/B/C/D.
2. **Exercise 2 (`READING`):** Bắt buộc đủ **Part 1** (đọc hiểu A/B/C/D kèm `evidenceQuote`) và **Part 2** (Cloze test điền từ A/B/C/D tương tác trực tiếp trong đoạn văn).
3. **Exercise 3 (`REWRITE & PARAGRAPH WRITING`):** Bắt buộc đủ **Part 1** (viết lại câu không đổi nghĩa) và **Part 2** (viết đoạn văn theo ngữ cảnh đề).
4. **Exercise 4 (`Listening`):** Hỗ trợ Dual Audio (`audioUrl` tùy chọn → fallback mặc định Web Speech API đọc `transcriptSegments` đa giọng) và khóa transcript khi đang ở `Exam Mode`.
5. **Exercise 5 (`Writing`):** Giữ nguyên đúng **4 chủ đề cốt lõi**:
   * `1. A family member`
   * `2. Your best friend`
   * `3. Your free time`
   * `4. Your daily routine`

---

## 3. Quy tắc Mobile-First (Ưu tiên Android)
* Thiết kế ưu tiên màn hình dọc điện thoại (`360px`–`430px`), **tuyệt đối không để tràn ngang (`overflow-x`)**.
* Vùng chạm tối thiểu `44×44 px` cho mọi nút bấm, phương án trắc nghiệm, nút điều khiển audio và nút đóng drawer.
* **Dark Mode là mặc định** (Slate 900 `#0F172A` / Slate 800 `#1E293B`), hỗ trợ chuyển Light Mode và lưu vào `localStorage`.
* Ngôn ngữ: Đề bài và ngữ liệu bằng tiếng Anh chuẩn CEFR A1–B1; giao diện điều khiển, hướng dẫn và giải thích lỗi bằng tiếng Việt rõ ràng.
* Xử lý tốt Android edge cases:
  * Autosave bản nháp khi gõ (debounce `500ms`) và khi `visibilitychange` / `pagehide`.
  * Tạm dừng Web Speech API khi tab bị ẩn (`visibilitychange`) để không chạy trôi lượt nghe Ex 4.
  * Có fallback xem Transcript có cảnh báo nếu thiết bị thiếu gói giọng tiếng Anh (`getVoices()` rỗng).

---

## 4. Quy tắc Tích hợp AI & Bảo mật (CRITICAL)
* **BYOK — Cấm Hardcode:** Tuyệt đối **KHÔNG** hardcode `apiKey` và **KHÔNG** hardcode cứng `modelName` trong mã nguồn. Luôn đọc động từ `useSettingsStore`.
* **Bảo mật API Key:**
  * Gửi key qua header `x-goog-api-key` (không gắn lên query URL).
  * Không `console.log` API key.
  * Tuyệt đối **KHÔNG** đưa `apiKey` vào file Export Backup tiến độ.
* **Resilient Parsing & Cache:**
  * Mọi phản hồi JSON từ AI phải đi qua `resilientParser` (bóc markdown fence nếu có) + `Zod` validation trước khi render.
  * Luôn kiểm tra `ai_cache` trong IndexedDB trước khi gọi mạng; dùng `AbortController` (timeout `30s`) và khóa nút chống bấm đúp.
* **Fallback Offline bắt buộc:** Khi chưa có key, mất mạng hoặc gặp lỗi `401/403/404/429/5xx`, ứng dụng phải chuyển mượt sang `offlineFallback` (chấm tự động, hiện `explanationVi`, diff Ex 3.1, heuristic check + bài mẫu cho Ex 3.2 & Ex 5) — không bao giờ treo màn hình.
* **Chống XSS:** Cấm dùng `dangerouslySetInnerHTML` cho nội dung từ AI hoặc JSON import. Render highlight lỗi và diff bằng React components từ dữ liệu có cấu trúc.

---

## 5. Quy chuẩn Mã nguồn & Kiến trúc
* **TypeScript Strict:** `strict: true`. Cấm dùng `any`; sử dụng `unknown` kết hợp `Zod` hoặc type guard.
* **Tách lớp rõ ràng (Separation of Concerns):**
  * `src/components/` & `src/features/`: Chỉ lo UI và tương tác; **không** gọi `fetch` hay truy cập `IndexedDB` trực tiếp.
  * `src/services/`: Xử lý AI client, Audio/TTS engine, IndexedDB và Backup/Restore.
  * `src/utils/scoring/`: Chứa các pure functions (`normalizeSentence`, `wordDiff`, `wordCounter`, `scoreCalculator`) để dễ test.
  * `src/schemas/`: Chứa toàn bộ `Zod` schema cho `ExamPackage` và AI responses.
* **Đặt tên & Cấu trúc:** Tuân thủ đúng cây thư mục tại Mục 10 của `SPEC.md`. Giữ mỗi component gọn gàng, dễ đọc; tách sub-component khi vượt quá ~250 dòng.

---

## 6. Quy trình Triển khai theo Milestone
Agent phải triển khai tuần tự từng Milestone trong Mục 11 của `SPEC.md`, **không nhảy cóc**:
1. **Milestone 1:** Khởi tạo dự án, cấu hình Tailwind + PWA, `types/`, `schemas/`, `db.ts`, 3 đề mẫu JSON (`A1`, `A2`, `B1`), layout Mobile-first Dark/Light và Trang chủ.
2. **Milestone 2:** `ExamWorkspacePage`, `QuestionPaletteSheet`, autosave, `Exercise1View` → `Exercise5View`, `dualAudioPlayer` và `WritingHubPage`.
3. **Milestone 3:** Bộ chấm điểm, `offlineFallback`, `ResultPage`, `ErrorBankPage`, `ImportExamModal` và `backupService`.
4. **Milestone 4:** `aiClient`, `promptBuilders`, `resilientParser`, `ai_cache`, `AITutorDrawer` và `SettingsPage`.
5. **Milestone 5:** Tối ưu lazy-load, kiểm thử toàn bộ 7 Test Cases trọng yếu trong `SPEC.md` và cấu hình deploy tĩnh.

---

## 7. Checklist Tự kiểm tra Trước khi Kết thúc Mỗi Milestone
Trước khi báo hoàn thành một Milestone hoặc tạo commit/PR, agent bắt buộc phải chạy và xác nhận:
* [ ] `npm run typecheck` (hoặc `tsc --noEmit`) — **0 lỗi TypeScript**.
* [ ] `npm run build` — build tĩnh thành công, không cảnh báo nghiêm trọng.
* [ ] Không có `apiKey` hay `modelName` bị hardcode trong source code.
* [ ] Không có `dangerouslySetInnerHTML` trong bất kỳ component nào.
* [ ] Đã kiểm tra bố cục trên viewport mobile (`390×844`) không tràn ngang.
* [ ] Mọi tính năng mới đều hoạt động được khi offline (không crash khi tắt mạng).