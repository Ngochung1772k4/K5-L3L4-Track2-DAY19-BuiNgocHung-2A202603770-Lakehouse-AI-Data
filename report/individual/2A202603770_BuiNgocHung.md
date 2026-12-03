# Báo cáo cá nhân — Lab 19

## 1. Thông tin

- **Họ và tên:** Bùi Ngọc Hưng
- **MSSV:** 2A202603770
- **Lớp:** K5 · L3/L4 · Track2 (Day 19)
- **Repo bài nộp:** `https://github.com/Ngochung1772k4/K5-L3L4-Track2-DAY19-BuiNgocHung-2A202603770-Lakehouse-AI-Data`
- **Commit được nộp:** `ad8c057` (`ad8c05747ef7723982b49e6f9164d34a36621872`) — commit chứa code `lab/src/template.py`, toàn bộ log trong `lab/results/` và báo cáo cá nhân (commit tiếp theo chỉ điền hash này vào báo cáo).
- **Python, hệ điều hành và phiên bản dependency thực tế:**
  - Hệ điều hành: `Windows-11-10.0.26200-SP0`
  - Python: `3.12.13` (môi trường ảo `.venv`)
  - Dependency: `numpy==2.0.2`, `pytest==8.4.2`

## 2. Tóm tắt cách làm

Trong Lab 19 (dữ liệu tổng hợp LogiX-VN), tôi hoàn thiện toàn bộ 7 TODO trong [`lab/src/template.py`](../../lab/src/template.py) (không chỉnh sửa `lakehouse_engine.py`, `lab/raw-data/`, bộ test hay file FROZEN), bao gồm 5 milestone core và phần mở rộng Stretch S1:

- **CP0 (Chuẩn bị môi trường):** Khởi tạo `.venv`, cài đặt `lab/config/requirements.txt`, kiểm tra toàn vẹn file khóa (`python lab/tools/check_frozen.py` → `FROZEN OK: 17/17 protected files match.`), chạy smoke test và đổi tên báo cáo cá nhân sang `report/individual/2A202603770_BuiNgocHung.md`.
- **CP1 / M1 (Time Travel & Run Manifest):** Triển khai `build_run_manifest` để tạo hợp đồng tái lập (ghim `run_id`, `table`, `snapshot_id`, `model_id`, `dimension`, `prompt_version`, `index_version`) và `run_time_travel_proof` để nạp `logix_corpus_v1.json` (có gắn `chunk_hash` bằng SHA-256), lưu `run_manifest.json`, cập nhật `logix_corpus_v2_update.json` qua `replace_rows_by_key`, rồi đọc ngược `snapshot_id` từ file manifest trên đĩa để time travel về v1 mà không rollback con trỏ `current-snapshot-id`.
- **CP2 / M2 (Direct Path vs. Catalog):** Triển khai `run_direct_vs_catalog_drill` đối chiếu `DirectPathTableReader` (đọc trực tiếp `metadata.json`, chặn mọi ghi bằng `PermissionError`) với `LocalIcebergCatalog` (ghi atomic qua CAS, tạo snapshot mới).
- **CP3 / M3 (Delete-But-Still-There):** Triển khai `run_delete_but_still_there_drill` bằng cách nạp riêng `logix_recalled_chunk.json` (`CHUNK-RECALL-01`) trong một commit tách biệt để quan sát 3 pha: xóa logic (`logical_delete`), loại snapshot khỏi metadata (`expire_snapshots(keep_last=1)`), và xóa vật lý file mồ côi trên đĩa (`remove_orphan_files()`).
- **CP4 / M4 (Hash-Keyed Incremental Re-Embed):** Triển khai `reembed_incremental` dùng khóa tổng hợp `(chunk_hash, model_id, dimension)` để bỏ qua các chunk không đổi nội dung và giữ nguyên toàn bộ hàng vector cũ (`list(existing_embeddings)`) khi chuyển chiều MRL từ `64` lên `128`.
- **CP5 / M5 (Partition Pruning):** Triển khai `run_partition_pruning_drill` với `partition_spec={"depot_buckets": 4, "region_truncate": 2}`, tách 8 chunk theo 4 `depot_id` thành 4 data files riêng biệt để manifest lưu partition summary chính xác cho `explain_pruning`.
- **Stretch S1 (v2 → v3 Upgrade):** Triển khai `run_v2_to_v3_upgrade_drill` nâng bảng từ `format-version: 2` lên `3` (`upgrade_to_v3`), xóa logic `CHUNK-SLA-04B` để sinh sidecar JSON mô phỏng Puffin Deletion Vector và đối chiếu time travel giữa snapshot v2 (8 dòng) và v3 (7 dòng có `_row_id`).

**Giới hạn của mô phỏng trong Lab 19:**
- `LocalIcebergCatalog` và `LocalIcebergTable` lưu metadata/manifest bằng JSON và dữ liệu bằng JSONL trên filesystem cục bộ (dùng khóa file hệ điều hành `msvcrt`/`fcntl` và `os.replace` để mô phỏng CAS), không tạo bảng Iceberg chuẩn (Parquet/Avro) hay REST Catalog phân tán để DuckDB/Spark mở trực tiếp.
- File `puffin/dv-*.json` ở S1 là JSON sidecar mô phỏng cơ chế Deletion Vector của Iceberg v3, không phải định dạng nhị phân Puffin chuẩn.
- Hàm `bucket_transform` trong engine dùng 4 byte đầu của MD5 modulo `N` thay vì hàm băm Murmur3 của Apache Iceberg production.
- `DeterministicMrlEmbedder` là test double tạo vector L2-normalized xác định từ SHA-256 của token (cắt tiền tố 32–1024 chiều), không tải model Qwen3-Embedding thật và không đánh giá chất lượng truy hồi ngữ nghĩa.

## 3. Kết quả và bằng chứng

- **Mã nguồn bài làm:** [`lab/src/template.py`](../../lab/src/template.py)
- **Commit chứa code và log:** `ad8c057`
- **Kiểm tra FROZEN:** `python lab/tools/check_frozen.py` → `FROZEN OK: 17/17 protected files match.`
- **Log chạy thực tế:**
  - Smoke run: [`lab/results/smoke-run.txt`](../../lab/results/smoke-run.txt)
  - Autograder Core (M1–M5): [`lab/results/pytest-core.txt`](../../lab/results/pytest-core.txt) (`8 passed, 2 deselected in 0.67s`)
  - Edge cases & FROZEN: [`lab/results/pytest-edge.txt`](../../lab/results/pytest-edge.txt) (`20 passed in 2.78s`)
  - Stretch S1 (v2 → v3): [`lab/results/pytest-stretch.txt`](../../lab/results/pytest-stretch.txt) (`2 passed, 8 deselected in 0.31s`)
  - Run Manifest của M1: [`lab/results/run_manifest.json`](../../lab/results/run_manifest.json)

### M1 — Time Travel và Run Manifest

- **Hàm triển khai:** `build_run_manifest`, `run_time_travel_proof` trong [`lab/src/template.py`](../../lab/src/template.py) (dòng 54–130).
- **Lệnh kiểm tra:**
  - `python lab/tools/test_lab.py lab/tests/autograder -q -m "not stretch"` (2/2 test M1 đạt trong `8 passed, 2 deselected`)
  - `python lab/src/template.py`
- **Bằng chứng log & manifest:** [`lab/results/pytest-core.txt`](../../lab/results/pytest-core.txt), [`lab/results/smoke-run.txt`](../../lab/results/smoke-run.txt), [`lab/results/run_manifest.json`](../../lab/results/run_manifest.json).
- **Hành vi quan sát được và giải thích:**
  - Khi nạp `logix_corpus_v1.json` (8 chunks, gắn `chunk_hash`), bảng tạo `snap_v1 = 1001`. File `run_manifest.json` được ghi xuống đĩa với `run_id = "run-20261202-1610-001"`, `table = "logix.policy_chunks"`, `snapshot_id = 1001`, `model_id = "Qwen3-Embedding-0.6B-LocalZeroKey"`, `dimension = 64`, `prompt_version = "ops-assistant-v2.3"`, `index_version = "cosine-mrl64-v1"`.
  - Sau khi cập nhật `logix_corpus_v2_update.json` bằng `replace_rows_by_key(..., key_field="chunk_id")`, bảng tiến lên `snap_v2 = 1002`.
  - Đọc ngược `run_manifest.json` từ đĩa và gọi `table.read_rows(snapshot_id=1001)` khôi phục đúng 8 `chunk_hash` của v1 và nội dung `CHUNK-COD-01A` ở snapshot cũ: `"Chinh sach thu ho COD LogiX-VN v1: Phi dich vu COD ap dung la 1.5% gia tri don hang tai 12 buu cuc Ha Noi."` (chứa **1.5%**).
  - Song song đó, `table.read_rows()` ở snapshot hiện hành trả về nội dung mới: `"Chinh sach thu ho COD LogiX-VN v2: Phi dich vu COD cap nhat thanh 2.0% gia tri don hang ap dung tu thang 12/2026."` (chứa **2.0%**).
  - Sau truy vấn time travel, `current_snapshot_after_time_travel = 1002 == snap_v2` và `read_did_not_rollback = True`, xác nhận time travel chỉ là thao tác đọc chỉ-xem, không làm đổi trạng thái `current-snapshot-id` của bảng (khác với lệnh `rollback_to_snapshot` có tạo metadata commit mới như kiểm chứng ở `test_edge_cases.py`).

### M2 — Direct Path và Catalog

- **Hàm triển khai:** `run_direct_vs_catalog_drill` trong [`lab/src/template.py`](../../lab/src/template.py) (dòng 136–181).
- **Lệnh kiểm tra:**
  - `python lab/tools/test_lab.py lab/tests/autograder -q -m "not stretch"` (1/1 test M2 đạt)
  - `python lab/tools/test_lab.py lab/tests/test_edge_cases.py lab/tests/test_frozen.py -q` (`20 passed`, bao gồm kiểm tra CAS và xung đột ghi đồng thời)
- **Bằng chứng log:** [`lab/results/pytest-core.txt`](../../lab/results/pytest-core.txt), [`lab/results/pytest-edge.txt`](../../lab/results/pytest-edge.txt), [`lab/results/smoke-run.txt`](../../lab/results/smoke-run.txt).
- **Hành vi quan sát được và giải thích:**
  - `DirectPathTableReader(table.metadata_path)` mở thẳng file metadata hiện tại và đọc được đúng `direct_read_count = 8` dòng từ v1.
  - Khi thử gọi `direct_reader.write_rows(...)`, reader lập tức ném `PermissionError` (`direct_write_blocked = True`) vì truy cập trực tiếp file không có lớp control plane để kiểm tra phiên bản hay thực hiện Compare-And-Swap (CAS).
  - Khi tải bảng qua `catalog.load_table("logix.policy_chunks")` và append thêm 1 bản ghi mới (`CHUNK-EXTRA-05A`), `LocalIcebergCatalog` thực hiện commit atomic, đẩy con trỏ snapshot từ `1001` lên `1002` (`catalog_snapshot_advanced = True`) và đọc lại được `catalog_count_after_write = 9` dòng.

### M3 — Delete-But-Still-There

- **Hàm triển khai:** `run_delete_but_still_there_drill` trong [`lab/src/template.py`](../../lab/src/template.py) (dòng 187–241).
- **Lệnh kiểm tra:**
  - `python lab/tools/test_lab.py lab/tests/autograder -q -m "not stretch"` (2/2 test M3 đạt)
  - `python lab/src/template.py`
- **Bằng chứng log:** [`lab/results/pytest-core.txt`](../../lab/results/pytest-core.txt), [`lab/results/smoke-run.txt`](../../lab/results/smoke-run.txt) (`exists_after_delete=True | exists_after_purge=False`).
- **Hành vi quan sát được và giải thích:**
  - Sau khi nạp 8 chunks v1 (`snap = 1001`), chunk thu hồi `CHUNK-RECALL-01` được nạp ở một commit riêng (`snap_before_delete = 1002`) tạo file vật lý riêng `data/part-*.jsonl`.
  - **Pha 1 — Sau `logical_delete(["CHUNK-RECALL-01"])`:** `present_in_latest = False` (snapshot mới nhất 1003 đã bỏ manifest chứa file thu hồi), nhưng `present_in_prior_snapshot = True` (vẫn đọc được nguyên văn chunk thu hồi qua `read_rows(snapshot_id=1002)`) và `physical_file_exists_after_delete = True` (file dữ liệu vẫn tồn tại trên đĩa).
  - **Pha 2 — Sau `expire_snapshots(keep_last=1)`:** metadata gỡ bỏ snapshot 1001 và 1002, nên truy vấn qua API catalog `read_rows(snapshot_id=1002)` ném `KeyError` (`prior_snapshot_readable_after_expire = False`). Tuy nhiên `expire_snapshots` chỉ cập nhật metadata, không unlink file nên `physical_file_exists_after_expire_before_orphan = True`.
  - **Pha 3 — Sau `remove_orphan_files()`:** engine đối chiếu danh sách file đang có trong `data/` và `puffin/` với tập file còn được snapshot sống tham chiếu, xóa vật lý đúng file dữ liệu thu hồi (`len(removed_orphan_files) == 1`, dạng `["data/part-<uid>.jsonl"]`). Lúc này `physical_file_exists_after_orphan_cleanup = False`, dữ liệu thu hồi mới thực sự bị gỡ khỏi ổ đĩa.

### M4 — Hash-Keyed Incremental Re-Embed

- **Hàm triển khai:** `reembed_incremental`, `run_hash_keyed_reembed_drill` trong [`lab/src/template.py`](../../lab/src/template.py) (dòng 247–322).
- **Lệnh kiểm tra:**
  - `python lab/tools/test_lab.py lab/tests/autograder -q -m "not stretch"` (2/2 test M4 đạt)
  - `python lab/src/template.py`
- **Bằng chứng log:** [`lab/results/pytest-core.txt`](../../lab/results/pytest-core.txt), [`lab/results/smoke-run.txt`](../../lab/results/smoke-run.txt) (`initial=8 | incremental=2`).
- **Hành vi quan sát được và giải thích:**
  - Xây dựng tập khóa `seen_keys` từ bộ 3 `(chunk_hash, model_id, dimension)` của `existing_embeddings` và khởi tạo `output = list(existing_embeddings)` để bảo toàn toàn bộ hàng vector hiện có.
  - **Lượt 1 (v1, 8 chunks, 64d):** bảng vector rỗng nên gọi embedder `initial_embed_calls = 8` lần.
  - **Lượt 2 (v2, 8 chunks, 64d):** trong 4 tài liệu chỉ `POL-COD-01` đổi nội dung ở 2 chunk (`CHUNK-COD-01A`, `CHUNK-COD-01B`), 6 chunk còn lại giữ nguyên `chunk_hash` nên bỏ qua; chỉ gọi embedder `incremental_embed_calls = 2` lần (giảm 75% chi phí tính toán).
  - **Lượt 3 (MRL cutover v2 sang 128d):** cùng nội dung v2 nhưng `dimension` đổi từ `64` → `128`, khóa mới chưa tồn tại nên gọi embedder `cutover_dim128_calls = 8` lần.
  - Tổng kết: `total_embedding_rows = 18` (`8` dòng v1@64d + `2` dòng v2-diff@64d + `8` dòng v2@128d) và `has_both_dim64_and_dim128 = True`, cho phép vector 64d và 128d cùng tồn tại song song trong giai đoạn chuyển đổi.

### M5 — Partition Pruning

- **Hàm triển khai:** `run_partition_pruning_drill` trong [`lab/src/template.py`](../../lab/src/template.py) (dòng 328–353).
- **Lệnh kiểm tra:**
  - `python lab/tools/test_lab.py lab/tests/autograder -q -m "not stretch"` (1/1 test M5 đạt)
  - `python lab/src/template.py`
- **Bằng chứng log:** [`lab/results/pytest-core.txt`](../../lab/results/pytest-core.txt), [`lab/results/smoke-run.txt`](../../lab/results/smoke-run.txt) (`files_pruned=3`).
- **Hành vi quan sát được và giải thích:**
  - Bảng `logix.policy_chunks_partitioned` cấu hình `partition_spec={"depot_buckets": 4, "region_truncate": 2}`. Nhóm 8 chunks v1 theo `depot_id` và gọi `append_rows` 4 lần để tạo 4 data files riêng với partition summary trên manifest:
    - `HN-CG` (`HN-NORTH`): `bucket(4, "HN-CG") = 1`, `truncate(2, "HN-NORTH") = "HN"` → `CHUNK-COD-01A`, `CHUNK-COD-01B`
    - `HN-DD` (`HN-CENTRAL`): `bucket(4, "HN-DD") = 0`, `truncate(2, "HN-CENTRAL") = "HN"` → `CHUNK-CUS-02A`, `CHUNK-CUS-02B`
    - `SG-Q1` (`SG-SOUTH`): `bucket(4, "SG-Q1") = 0`, `truncate(2, "SG-SOUTH") = "SG"` → `CHUNK-SUP-03A`, `CHUNK-SUP-03B`
    - `DN-HC` (`DN-CENTRAL`): `bucket(4, "DN-HC") = 3`, `truncate(2, "DN-CENTRAL") = "DN"` → `CHUNK-SLA-04A`, `CHUNK-SLA-04B`
  - Khi chạy `explain_pruning(region_prefix="HN", depot_id="HN-CG")`, điều kiện mục tiêu là `bucket = 1` và `prefix = "HN"`:
    - `total_files = 4`, `files_scanned = 1` (chỉ đọc file của `HN-CG`), `files_pruned = 3` (đạt yêu cầu `>= 2`: loại `SG-Q1`, `DN-HC` theo cả prefix và bucket; loại `HN-DD` dù cùng prefix `"HN"` nhờ `bucket = 0 != 1`).
    - Kết quả lọc trả về đúng `matched_chunk_ids = ["CHUNK-COD-01A", "CHUNK-COD-01B"]`.

### Stretch S1: v2→v3 (tùy chọn, +5)

- **Trạng thái:** Đã hoàn thành. Điểm bonus tối đa `+5` tách riêng khỏi `100` điểm core theo [`docs/RUBRIC.md`](../../docs/RUBRIC.md).
- **Hàm triển khai:** `run_v2_to_v3_upgrade_drill` trong [`lab/src/template.py`](../../lab/src/template.py) (dòng 359–383).
- **Lệnh kiểm tra:** `python lab/tools/test_lab.py lab/tests/autograder -m stretch -q`
- **Bằng chứng log:** [`lab/results/pytest-stretch.txt`](../../lab/results/pytest-stretch.txt) (`2 passed, 8 deselected in 0.31s`), [`lab/results/smoke-run.txt`](../../lab/results/smoke-run.txt) (`format_version=3`).
- **Hành vi quan sát được và giải thích:**
  - Khởi tạo `logix.policy_v2_to_v3` ở `format_version=2`, nạp 8 chunks v1 tạo `snap_v2 = 1001`.
  - Gọi `table.upgrade_to_v3()` nâng metadata lên `format_version_after_upgrade = 3` và bật `row-lineage-enabled = True` (mỗi dòng có `_row_id` cố định từ 1 đến 8).
  - Gọi `table.logical_delete(["CHUNK-SLA-04B"])` tạo `snap_v3 = 1002`. Vì bảng đã ở v3, engine không viết lại file dữ liệu mà tạo file sidecar `puffin/dv-<uid>-0.json` (`puffin_dv_created = True`) ghi nhận `referenced_data_file` và `deleted_row_ids` của dòng bị xóa.
  - Đọc time travel song song ở cả hai phiên bản: `v2_snapshot_count = 8`, `v3_snapshot_count = 7` (chênh đúng `1` dòng là `CHUNK-SLA-04B`), và toàn bộ 7 dòng ở `snap_v3` đều mang trường `_row_id` (`row_ids_present = True`).
  - Đã đối chiếu thêm cú pháp SQL tham khảo tại [`docs/references/duckdb/iceberg_duckdb_reference.sql`](../../docs/references/duckdb/iceberg_duckdb_reference.sql) (`AT (VERSION => ...)`, `MERGE INTO`, `PARTITIONED BY (bucket(...), truncate(...))`, `EXPLAIN`, `expire_snapshots`/`remove_orphan_files`).

## 4. Quyết định kỹ thuật

**Quyết định chính: Giữ nguyên toàn bộ hàng vector cũ (append-only coexistence) theo khóa `(chunk_hash, model_id, dimension)` trong M4 và tách file theo phân vùng `depot_id` trong M5.**

- **Đầu vào / Đầu ra (M4):**
  - *Đầu vào:* danh sách `chunks` hiện tại, bảng `existing_embeddings`, `embedder`, `model_id`, `dimension`.
  - *Đầu ra:* danh sách `output` gồm toàn bộ các hàng vector đã có trước đó cộng thêm những hàng mới sinh cho các khóa `(chunk_hash, model_id, dimension)` chưa từng xuất hiện (tổng 18 dòng sau 3 pha: v1@64d, v2@64d, v2@128d).
- **Đánh đổi (Trade-off):**
  - *Nhược điểm:* Tốn thêm dung lượng lưu trữ tạm thời (18 hàng thay vì chỉ giữ 8 hàng của cấu hình mới nhất) và cần bước dọn dẹp (compaction / retention) sau khi cutover hoàn tất.
  - *Ưu điểm:* Đảm bảo **zero-downtime cutover** và **reproducibility** — các truy vấn/run manifest cũ dùng index 64d vẫn hoạt động hoặc có thể đối chiếu lại trong khi pipeline đang dựng và kiểm thử index 128d mới; đồng thời các lần cập nhật cục bộ ở cùng cấu hình chỉ phải re-embed đúng phần chunk đổi hash (2/8 chunks).
- **Tách file theo `depot_id` (M5):** Nếu append cả 8 chunks vào cùng 1 file JSONL, manifest summary sẽ chứa tất cả bucket `{0, 1, 3}` và prefix `{"DN", "HN", "SG"}` khiến mọi truy vấn phải scan `1/1` file (không prune được). Tách 4 commit theo 4 `depot_id` đánh đổi bằng nhiều file nhỏ hơn (trong production cần kiểm soát small-file problem bằng compaction), nhưng giúp manifest loại ngay 3/4 file trước khi mở file dữ liệu.
- **Phân biệt Production vs. Engine mô phỏng Lab 19:**
  - *Catalog & Concurrency:* Production dùng REST Catalog (HTTP `GET loadTable` / `POST updateTable`, CAS phân tán trên database/object store); lab mô phỏng trên máy cục bộ bằng khóa file (`msvcrt`/`fcntl`) và `os.replace` trên `catalog.json`.
  - *Storage & Metadata:* Production dùng file cột Parquet/ORC, manifest Avro và Puffin binary Deletion Vectors (Roaring Bitmap); lab dùng JSON/JSONL và file sidecar `puffin/dv-*.json`.
  - *Partition Hash & Embedding:* Production dùng Murmur3 cho `bucket(N, col)` và model embedding ngữ nghĩa (như Qwen3-Embedding); lab dùng MD5 modulo `N` và `DeterministicMrlEmbedder` băm token để kiểm đếm chính xác số lần gọi mà không cần GPU/API key.

## 5. Khó khăn và cách xử lý

### Lỗi thực tế gặp phải

1. **Cài đặt `lab/config/requirements.txt` thất bại trên Python 3.13 (`numpy==2.0.2`):**
   - *Hiện tượng & cách tái hiện:* Khi dùng Python 3.13 chạy `pip install -r lab/config/requirements.txt`, cài đặt thất bại với lỗi `ERROR: Unknown compiler(s)`. Nguyên nhân là `numpy==2.0.2` không có wheel biên dịch sẵn cho Python 3.13 nên `pip` buộc phải build từ mã nguồn, trong khi máy không có trình biên dịch C.
   - *Ràng buộc & cách xử lý:* Vì `lab/config/requirements.txt` thuộc danh sách khóa `lab/config/FROZEN.sha256`, không được phép nâng cấp hay sửa phiên bản `numpy`. Cách xử lý là tạo lại môi trường ảo `.venv` bằng Python 3.12 qua `uv venv --python 3.12` (tạo ra `CPython 3.12.13`), sau đó cài lại `lab/config/requirements.txt` bằng wheel có sẵn thành công.
   - *Kiểm tra lại:* Chạy `.venv\Scripts\python.exe lab/tools/check_frozen.py` xác nhận `FROZEN OK: 17/17 protected files match.`, tiếp đó chạy lại toàn bộ bộ test core, edge/frozen và stretch đều đạt.

### Các rủi ro chủ động phòng ngừa (không phát sinh lỗi thực tế)

2. **Phòng ngừa sai lệch hành vi ở M1 (đọc manifest từ đĩa) và M4 (bảo toàn vector cũ):**
   - *Rủi ro cần tránh:* Ở M1 nếu dùng lại biến cục bộ `snap_v1` thay vì đọc ngược `run_manifest.json` từ đĩa sẽ không đúng luồng audit từ artifact; ở M4 nếu khởi tạo danh sách rỗng thay vì giữ `list(existing_embeddings)` sẽ làm mất vector 64d cũ khi cutover sang 128d.
   - *Biện pháp kiểm soát:* Đọc trực tiếp `loaded_manifest["snapshot_id"]` từ tệp `run_manifest.json` trên đĩa, sao chép nguyên trạng sang `lab/results/run_manifest.json`, và giữ nguyên toàn bộ hàng `existing_embeddings` trong `reembed_incremental` (xác minh qua `test_m4_vector_coexistence_preserves_old_and_new_mrl_dimensions`).
3. **Phòng ngừa vi phạm FROZEN và sai khác line ending (LF/CRLF) trên Windows:**
   - *Rủi ro cần tránh:* Chỉnh nhầm file trong danh sách khóa hoặc đổi line ending làm lệch SHA-256 trong `lab/config/FROZEN.sha256`.
   - *Biện pháp kiểm soát:* Chỉ chỉnh sửa `lab/src/template.py`, `lab/results/` và báo cáo cá nhân; chạy kiểm chứng `check_frozen.py` (`17/17`) và toàn bộ `test_edge_cases.py`, `test_frozen.py`.

## 6. Tự đánh giá và sử dụng AI

### Đối chiếu theo [`docs/RUBRIC.md`](../../docs/RUBRIC.md)

| Tiêu chí | Điểm tối đa | Tự đánh giá | Trạng thái & Bằng chứng |
|---|---:|---:|---|
| CP1 / M1 — Time Travel và Run Manifest *(bắt buộc)* | 25 | 25 | Đạt: 2/2 test M1 xanh ([`pytest-core.txt`](../../lab/results/pytest-core.txt)), có [`run_manifest.json`](../../lab/results/run_manifest.json); đọc được `1.5%` ở `snap_v1=1001`, `2.0%` ở `snap_v2=1002`, không rollback. |
| CP2 / M2 — Direct Path và Catalog | 10 | 10 | Đạt: 1/1 test M2 xanh ([`pytest-core.txt`](../../lab/results/pytest-core.txt)); direct path đọc 8 dòng và chặn ghi (`PermissionError`), catalog ghi dòng thứ 9 và tăng snapshot. |
| CP3 / M3 — Delete-But-Still-There *(bắt buộc)* | 25 | 25 | Đạt: 2/2 test M3 xanh ([`pytest-core.txt`](../../lab/results/pytest-core.txt)); chứng minh đủ 3 pha logical delete → expire snapshots → remove orphan files. |
| CP4 / M4 — Hash-Keyed Incremental Re-Embed *(bắt buộc)* | 25 | 25 | Đạt: 2/2 test M4 xanh ([`pytest-core.txt`](../../lab/results/pytest-core.txt)); số lần gọi 8 / 2 / 8, tổng 18 hàng vector, đồng thời có 64d và 128d. |
| CP5 / M5 — Partition Pruning | 15 | 15 | Đạt: 1/1 test M5 xanh ([`pytest-core.txt`](../../lab/results/pytest-core.txt)); 4 files, pruned 3 files (`>= 2`), trả đúng `CHUNK-COD-01A`, `CHUNK-COD-01B`. |
| **Tổng điểm chính (Core)** | **100** | **100** | Đạt điều kiện bắt buộc M1/M3/M4 và `FROZEN OK: 17/17` ([`pytest-edge.txt`](../../lab/results/pytest-edge.txt)). |
| Stretch S1 — v2→v3 *(tùy chọn, tách riêng)* | +5 | +5 | Đạt: 2/2 test stretch xanh ([`pytest-stretch.txt`](../../lab/results/pytest-stretch.txt)); `format_version=3`, snapshot 8/7 dòng, `_row_id` và `puffin/dv-*.json`. |

- **Điểm tự ước lượng:** `100/100` điểm chính + `+5/5` bonus stretch *(kết quả chính thức phụ thuộc đánh giá code, kiểm chứng và vấn đáp tại lớp của TA)*.
- **Mục cần hoàn tất trước khi nộp LMS:** Đẩy (`git push`) nhánh `main` lên repo cá nhân và nộp link repo trên LMS trước hạn `23:59 GMT+7 ngày 03/12/2026`.

### Sử dụng công cụ AI và tự kiểm chứng

- **Công cụ AI đã sử dụng:** Claude và Antigravity.
- **Mục đích sử dụng:** Hỗ trợ đọc hiểu cấu trúc repo và `lakehouse_engine.py`, gợi ý triển khai các hàm TODO 1–7 trong `lab/src/template.py`, rà soát điều kiện biên, đối chiếu checklist nộp bài và biên tập trình bày báo cáo dựa trên log thực tế.
- **Cách tự kiểm chứng:** Toàn bộ file log ([`pytest-core.txt`](../../lab/results/pytest-core.txt), [`pytest-edge.txt`](../../lab/results/pytest-edge.txt), [`pytest-stretch.txt`](../../lab/results/pytest-stretch.txt), [`smoke-run.txt`](../../lab/results/smoke-run.txt)) và [`run_manifest.json`](../../lab/results/run_manifest.json) đều được tạo bằng cách chạy lệnh thật cục bộ trên máy cá nhân (không sửa tay output, không chỉnh sửa file FROZEN). Đã chạy kiểm tra lại `check_frozen.py`, smoke run và toàn bộ 30 test (`8 core + 20 edge/frozen + 2 stretch`), đối chiếu từng kết quả trả về (`snap_v1`, `snap_v2`, `bucket`, `truncate`, `removed_orphan_files`, số hàng vector, sidecar DV) để nắm vững và giải thích được khi vấn đáp với TA.

## 7. Tài liệu tham khảo

- Tài liệu đề bài và hướng dẫn trong repo: [`README.md`](../../README.md), [`docs/student_guide.md`](../../docs/student_guide.md), [`docs/CHECKPOINTS.md`](../../docs/CHECKPOINTS.md), [`docs/exercises.md`](../../docs/exercises.md), [`docs/RUBRIC.md`](../../docs/RUBRIC.md), [`docs/RULES.md`](../../docs/RULES.md), [`docs/SUBMISSION.md`](../../docs/SUBMISSION.md).
- Tài liệu mô phỏng & đối chiếu SQL trong repo: [`docs/references/README.md`](../../docs/references/README.md), [`docs/references/duckdb/iceberg_duckdb_reference.sql`](../../docs/references/duckdb/iceberg_duckdb_reference.sql).
- Apache Iceberg Table Specification (v2 / v3, snapshots, partition transforms, row lineage): https://iceberg.apache.org/spec/
- Apache Iceberg Puffin Specification (Deletion Vectors): https://iceberg.apache.org/puffin-spec/
