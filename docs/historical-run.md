# Archived execution evidence

Transcribed from the saved outputs visible in the source Colab notebook during repository preparation. These logs were not regenerated. No patient text or prediction documents are included. They establish an observed processing run, not accuracy, completeness, or independent reproducibility.

Source notebook: `Qwen2.5_7B_High_Recall_Extraction-batch2.ipynb`.

## Batch 2 log

```text
--- BẮT ĐẦU TRÍCH XUẤT BATCH 2 (50 FILES: File 51 -> 100) ---
[51/100] Doc 51: Trích xuất 25 ứng viên (129.8s)
[52/100] Doc 52: Trích xuất 6 ứng viên (57.6s)
[53/100] Doc 53: Trích xuất 28 ứng viên (114.9s)
[54/100] Doc 54: Trích xuất 17 ứng viên (113.2s)
[55/100] Doc 55: Trích xuất 17 ứng viên (313.0s)
[56/100] Doc 56: Trích xuất 24 ứng viên (114.8s)
[57/100] Doc 57: Trích xuất 26 ứng viên (125.3s)
[58/100] Doc 58: Trích xuất 36 ứng viên (180.0s)
[59/100] Doc 59: Trích xuất 28 ứng viên (137.0s)
[60/100] Doc 60: Trích xuất 12 ứng viên (47.5s)
[61/100] Doc 61: Trích xuất 18 ứng viên (71.7s)
[62/100] Doc 62: Trích xuất 28 ứng viên (111.6s)
[63/100] Doc 63: Trích xuất 10 ứng viên (329.1s)
[64/100] Doc 64: Trích xuất 16 ứng viên (60.8s)
[65/100] Doc 65: Trích xuất 10 ứng viên (291.3s)
[66/100] Doc 66: Trích xuất 18 ứng viên (76.7s)
[67/100] Doc 67: Trích xuất 19 ứng viên (118.3s)
[68/100] Doc 68: Trích xuất 17 ứng viên (64.1s)
[69/100] Doc 69: Trích xuất 18 ứng viên (76.8s)
[70/100] Doc 70: Trích xuất 9 ứng viên (295.0s)
[71/100] Doc 71: Trích xuất 4 ứng viên (286.1s)
[72/100] Doc 72: Trích xuất 1 ứng viên (301.3s)
[73/100] Doc 73: Trích xuất 18 ứng viên (103.5s)
[74/100] Doc 74: Trích xuất 17 ứng viên (76.8s)
[75/100] Doc 75: Trích xuất 28 ứng viên (98.7s)
[76/100] Doc 76: Trích xuất 27 ứng viên (90.5s)
[77/100] Doc 77: Trích xuất 23 ứng viên (101.4s)
[78/100] Doc 78: Trích xuất 3 ứng viên (296.6s)
[79/100] Doc 79: Trích xuất 27 ứng viên (89.5s)
[80/100] Doc 80: Trích xuất 12 ứng viên (44.2s)
[81/100] Doc 81: Trích xuất 10 ứng viên (102.2s)
[82/100] Doc 82: Trích xuất 12 ứng viên (44.7s)
[83/100] Doc 83: Trích xuất 13 ứng viên (46.3s)
[84/100] Doc 84: Trích xuất 16 ứng viên (65.9s)
[85/100] Doc 85: Trích xuất 5 ứng viên (56.4s)
[86/100] Doc 86: Trích xuất 21 ứng viên (86.0s)
[87/100] Doc 87: Trích xuất 22 ứng viên (112.5s)
[88/100] Doc 88: Trích xuất 24 ứng viên (101.0s)
[89/100] Doc 89: Trích xuất 12 ứng viên (75.8s)
[90/100] Doc 90: Trích xuất 21 ứng viên (84.1s)
[91/100] Doc 91: Trích xuất 21 ứng viên (101.2s)
[92/100] Doc 92: Trích xuất 30 ứng viên (128.3s)
[93/100] Doc 93: Trích xuất 10 ứng viên (47.7s)
[94/100] Doc 94: Trích xuất 30 ứng viên (132.8s)
[95/100] Doc 95: Trích xuất 14 ứng viên (57.3s)
[96/100] Doc 96: Trích xuất 3 ứng viên (21.7s)
[97/100] Doc 97: Trích xuất 19 ứng viên (84.2s)
[98/100] Doc 98: Trích xuất 27 ứng viên (103.7s)
[99/100] Doc 99: Trích xuất 20 ứng viên (110.4s)
[100/100] Doc 100: Trích xuất 5 ứng viên (43.3s)
--> HOÀN THÀNH BATCH 2 (50 file sau) trong 5937.2s
```

## Original final summary

The summary is retained as historical evidence only. Its relationship to the batch logs has not been verified against the underlying JSON files.

```text
=== BÁO CÁO THREE-STAGE HIGH RECALL EXTRACTION ===
Tổng số ứng viên trích xuất: 877
Phân bố theo nhãn: {'CHẨN_ĐOÁN': 218, 'TRIỆU_CHỨNG': 382, 'THUỐC': 117, 'KẾT_QUẢ_XÉT_NGHIỆM': 81, 'TÊN_XÉT_NGHIỆM': 79}
Số lượng thực thể bị dính lỗi Typo (CHẨNZ_ĐOÁN): 0 (Yêu cầu: 0)
--> Đã đóng gói ZIP thành công: /content/drive/MyDrive/ViettelRace/qwen_7b_high_recall_candidates.zip (0.03 MB)
```
