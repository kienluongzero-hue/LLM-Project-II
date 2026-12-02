# Vietnamese Instruction Fine-tuning on Kaggle

Notebook chính: [`kaggle_vietnamese_instruction_finetuning.ipynb`](./kaggle_vietnamese_instruction_finetuning.ipynb)

## Cách chạy

1. Tạo Kaggle Notebook mới và upload file `.ipynb`.
2. Bật **Internet** để tải model, dataset, package và SEA-IFEval checker.
3. Chọn accelerator **GPU T4 x2**. Notebook chủ động chỉ dùng GPU 0 để phép đo VRAM giữa LoRA, QLoRA và LoRA+ nhất quán trên một T4 16 GB.
4. Chạy lần lượt từ trên xuống. Không đổi seed hoặc tập dữ liệu giữa hai phương pháp.
5. Tải hai file sau khi hoàn tất:
   - `/kaggle/working/vietnamese_llm_project_artifacts.zip`: toàn bộ kết quả và adapter để lưu trữ.
   - `/kaggle/working/vietnamese_llm_report_bundle.zip`: gói nhẹ chỉ chứa số liệu/log/generation cần gửi lại để viết báo cáo.

## Thí nghiệm mặc định

- Base model: `Qwen/Qwen2.5-1.5B`
- Dataset: `bkai-foundation-models/vi-alpaca`
- Train/validation: 3.000/200 mẫu, seed 42
- Methods: LoRA FP16, QLoRA NF4 4-bit và LoRA+ FP16
- Evaluation: SEA-IFEval Vietnamese, greedy decoding
- LoRA: rank 16, alpha 32, dropout 0.05, `all-linear`
- LoRA+: cùng adapter như LoRA, `lr_A=5e-5`, `lr_B/lr_A=16`
- Training: 2 epochs, effective batch size 16, max length 1024

## Artefact phục vụ báo cáo

Notebook xuất tự động:

- thông tin GPU, package và cấu hình đầy đủ;
- thống kê làm sạch, loại trùng và độ dài token;
- train/validation split có `source_index` để tái lập;
- danh sách tham số adapter và tỷ lệ tham số trainable;
- training/evaluation loss theo step/epoch;
- runtime, throughput, peak allocated/reserved VRAM;
- toàn bộ 105 prompt và response SEA-IFEval cho từng model;
- accuracy, language-normalized accuracy và kết quả theo subcategory;
- bảng so sánh cuối, biểu đồ PNG và các ví dụ định tính;
- adapter LoRA/QLoRA/LoRA+ cùng tokenizer.

Dataset BKAI hiện không khai báo license rõ ràng trên dataset card. Không công khai lại dataset hoặc adapter trước khi làm rõ điều kiện sử dụng.
