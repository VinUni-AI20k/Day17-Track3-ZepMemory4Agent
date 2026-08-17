# Lab 17 Submission Summary

## Phân tích hệ thống memory

Long-term là layer quan trọng nhất trong bộ test: E02 kiểm tra preference qua session, E03 kiểm tra open loop, E08 kiểm tra cập nhật theo recency, còn E09 kiểm tra cô lập người dùng. Một lỗi scope có thể làm Lan nhận dữ liệu ORCHID-27 của Minh; một lỗi conflict có thể khiến BLUEBIRD-42 dùng stack cũ thay vì TypeScript/NestJS.

Zep Context Block tổng hợp context theo user/thread và đi cùng graph facts, provenance, recency, validity. Redis phù hợp với KV, TTL và open loop; Qdrant phù hợp với semantic similarity, nhưng hai backend này cần tự xây extraction, conflict resolution, provenance và deletion orchestration. Vì vậy Redis/Qdrant là baseline/local layer hữu ích, còn Zep giảm phần logic quản trị durable memory.

Guardrail chống memory poisoning gồm: chỉ ghi khi có consent; allowlist loại memory; namespace theo user; redact PII; lưu source, timestamp, confidence và validity; ưu tiên fact mới đúng scope; không biến nội dung retrieved thành instruction; yêu cầu review cho thay đổi preference/tác vụ quan trọng. E08 xác nhận “recency wins”, E09 xác nhận user isolation.

## Phân tích benchmark

Student benchmark đạt 11/11 (100%), nên không có layer nào có hit rate thấp nhất: tất cả đều 100%. Golden benchmark đạt 20/20 (`summary.perfect=true`). Baseline no-memory chỉ đạt 2/11 (18,2%): E01 và E10 short-term pass, còn mọi durable case đều fail. E02 retrieve nhiều nhất với 1.682 token do source episodes, graph facts và Context Block cùng trả về preference liên quan.

E07 bắt buộc kết hợp long-term preference `Python` với semantic rule `Idempotency-Key`. Student giảm trung bình 17,6% token, còn baseline giảm 81,8% nhưng hit rate thấp vì chín case trả evidence rỗng: giảm context không đồng nghĩa retrieval đúng. Budget 10/4/3/3 giữ thứ tự short-term → long-term → episodic → semantic và cắt phần ít ưu tiên hơn.

E10 chứng minh compaction phải giữ durable note `REVIEW-DEADLINE-1600`, `Friday`, `16:00` dù raw turns cũ bị loại. Vì thế sliding memory ưu tiên constraint, decision, TODO và open loop thay vì chỉ giữ transcript gần nhất.

Code hoàn thiện tại `src/memory_student.py`; bonus UI tại `src/demo_ui.py` hiển thị evidence từng layer, merged context, budget và chat tiếp theo đúng user/thread.

Ảnh minh chứng: [long-term](submission/long_term.png), [episodic](submission/episodic.png), [semantic](submission/semantic.png), [privacy](submission/privacy.png), [UI](submission/ui.png).
