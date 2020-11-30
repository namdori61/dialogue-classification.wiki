# Approach

## Approach 1
- 배경: 데이터 불균형 (사기 레이블이 약 0.37%)
- 수행: 데이터가 풍부하므로 사기 개수에 맞춰서 1:1로 정상 데이터 샘플링 후 학습
- 결과:
  1. 실제 0.01%의 불균형 데이터에 대해 테스트 해보니 성능이 안나옴, 특히 precision 이 0에 가깝고, recall 만 높음
  2. Dialogue encoding 방법에서 화자와 대화 흐름이 고려되는 sequential한 방법론(lstm)이 성능이 약 10%p 높음
  3. Tokenize 방법에서 형태소 기반(mecab) 방법론이 BPE(sentence-piece) 방법론보다 성능이 약 2%p 높음 (BPE는 Token 개수 설정에 따라 성능 차이가 큼)
- 원인 분석:
  1. 적극적인 사기 탐지로 인한 사기 건수 감소 및 data drift (데이터 특성 및 분포 변화)
  2. 학습 과정에서 샘플링으로 인한 정상 클래스의 information loss (모델이 정상 클래스의 특서을 제대로 학습 못함)

## Approach 2
- 배경: 데이터 불균형 및 approach1의 문제점 (data drift, information loss)
- 수행:
  1. data drift 방지: 적극적인 사기 탐지 수행 이전 데이터로 실험 (3,4월 데이터를 다시 만들어서 실험)
  2. information loss 방지: 샘플링 할때 9:1 로 정상 클래스 information loss를 감소. HPO objective function 을 accuracy 에서 loss로 변경 (accuracy는 불균형 데이터셋에서 적절치 않은 metric)
- 결과:기존 1:1 비율에 비해서 pr, rc 성능이 좋아짐
- 원인 분석: major class(정상 거래)의 information loss 감소. data drift는 없는 것으로 판단.

# Check data drift
| Experiments Name | Tokenize | Sent. Encoding | Dialg. Encoding | 04.01(1d) PR/RC | 04.07(7d) PR/RC | 04.14(14d) PR/RC | 04.30(30d) PR/RC | 06.01(60d) PR/RC |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 03_tkm_bilstm_lstm_md20_ms20_bc64_tr5 | Morpheme | BiLSTM | LSTM | 0.8164 / 0.5852 | 0.8208 / 0.5792 | 0.7922 / 0.6082 | 0.1414 / 0.3889 | 0.2164 / 0.6864 |
| 03_tkb_bilstm_lstm_md20_ms20_bc64_tr5 | BPE | BiLSTM | LSTM | 0.7178 / 0.5990 | 0.7375 / 0.6193 | 0.7014 / 0.6210 | 0.0971 / 0.4167 | 0.1423 / 0.7012 |
| 03_tkj_cnn_md20_ms20_bc128_tr10 | Jamo |  | CNN | 0.6510 / 0.3553 | 0.6890 / 0.3663 | 0.6619 / 0.3783 | 0.0456 / 0.1667 | 0.1263 / 0.4349 |
| 03_tkm_tf_bc64_lr2e-5_wm10000_tr5 | Morpheme |  | Transformer | 0.7881 / 0.4765 | 0.8071 / 0.4822 | 0.7981 / 0.5094 | 0.1106 / 0.3194 | 0.1994 / 0.5947 |
| 03_tkb_tf_bc64_lr2e-5_wm10000_tr10 | BPE |  | Transformer | 0.7056 / 0.4564 | 0.6459 / 0.3312 | 0.6424 / 0.3498 | 0.0447 / 0.1528 | 0.1485 / 0.5740 |
| 03_tkm_mbert_bc16_lr2e-5_wm10000 | mBERT |  | mBERT | 0.6915 / 0.5602 | 0.6991 / 0.5629 | 0.6815 / 0.5978 | 0.0654 / 0.3472 | 0.1286 / 0.6775 |
| 03_tkm_kobert_bc16_lr2e-5_wm10000 | KoBERT |  | KoBERT | 0.2000 / 0.0145 | 0.1456 / 0.0094 | 0.1354 / 0.0097 | 0.0152 / 0.0139 | 0.0073 / 0.0059 |
| 03_tkm_kcbert_bc16_lr2e-5_wm10000 | KcBERT |  | KcBERT | 0.7606 / 0.5963 | 0.7681 / 0.5974 | 0.7543 / 0.6255 | 0.1140 / 0.4306 | 0.1718 / 0.7160 |



# Results & HPO(Hyperparameter Optimization)

## Analysis

### BERT model anaysis
- 목표: 각 BERT 모델 간의 성능 차이 이유? (특히, KoBERT가 성능이 낮은 이유)
- 가설: KoBERT는 vocabulary 크기가 작아서 학습 데이터 토크나이징 이후 UNK 토큰 비율이 높은 것이 원인으로 판단됨.


## Total model results
| Experiments Name | Best Trial | Tokenize | Sent. Encoding | Dialg. Encoding | Test Accuracy | Test Precision | Test Recall | Test F1 | Test AUC |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 03_tkm_bilstm_lstm_md20_ms20_bc64_tr5 | 01 | Morpheme | BiLSTM | LSTM | 0.9784 | 0.9390 | 0.8335 | 0.8831 | 0.9816 | 0.9816 |
| 03_tkb_bilstm_lstm_md20_ms20_bc64_tr5 | 01 | BPE | BiLSTM | LSTM | 0.9758 | 0.8941 | 0.8539 | 0.8736 | 0.9798 |
| 03_tkj_cnn_md20_ms20_bc128_tr10 | 04 | Jamo |  | CNN | 0.9535 | 0.8791 | 0.6088 | 0.7194 | 0.9273 |
| 03_tkm_tf_bc64_lr2e-5_wm10000_tr5 | 07 | Morpheme |  | Transformer | 0.9712 | 0.9239 | 0.7692 | 0.8395 | 0.9685 |
| 03_tkb_tf_bc64_lr2e-5_wm10000_tr10 | 08 | BPE |  | Transformer | 0.9647 | 0.8845 | 0.7354 | 0.8031 | 0.8031 |
| 03_tkm_mbert_bc16_lr2e-5_wm10000 |  | mBERT |  | mBERT | 0.9684 | 0.8515 | 0.8202 | 0.8356 | 0.9024 |
| 03_tkm_kobert_bc16_lr2e-5_wm10000 |  | KoBERT |  | KoBERT | 0.9026 | 0.5424 | 0.0327 | 0.0617 | 0.5148 |
| 03_tkm_kcbert_bc16_lr2e-5_wm10000 |  | KcBERT |  | KcBERT | 0.9771 | 0.9103 | 0.8498 | 0.8790 | 0.9204 |


## Token model

### Imbalance(1:9) dataset (Approach 2)

| Best Trial | Experiments Name | Tokenize | Sent. Encoding | Dialg. Encoding | Max Sent. Length | Max Dialg. Length | Batch Size | Trials | Val. Loss | Testset | Test PR | Test RC | Test F1 |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 0 | 03_tkm_boe_boe_md20_ms20_bc64_tr5 | Morpheme | BOE | BOE | 20 | 20 | 64 | 5 | 0.1920 | Imbalance(1:9) | 0.7721 | 0.5087 | 0.6133 |
| 0 | 03_tkb_boe_boe_md20_ms20_bc64_tr5 | BPE | BOE | BOE | 20 | 20 | 64 | 5 | 0.1916 | Imbalance(1:9) | 0.7760 | 0.4883 | 0.5994 |
| 0 | 03_tkm_boe_lstm_md20_ms20_bc64_tr5 | Morpheme | BOE | LSTM | 20 | 20 | 64 | 5 | 0.0867 | Imbalance(1:9) | 0.9106 | 0.8008 | 0.8522 |
| 0 | 03_tkb_boe_lstm_md20_ms20_bc64_tr5 | BPE | BOE | LSTM | 20 | 20 | 64 | 5 | 0.0885 | Imbalance(1:9) | 0.8983 | 0.8121 | 0.8530 |
| 3 | 03_tkm_lstm_boe_md20_ms20_bc64_tr5 | Morpheme | LSTM | BOE | 20 | 20 | 64 | 5 | 0.1695 | Imbalance(1:9) | 0.8776 | 0.6149 | 0.7231 |
| 3 | 03_tkb_lstm_boe_md20_ms20_bc64_tr5 | BPE | LSTM | BOE | 20 | 20 | 64 | 5 | 0.1768 | Imbalance(1:9) | 0.7820 | 0.5863 | 0.6702 |
| 4 | 03_tkm_lstm_lstm_md20_ms20_bc64_tr5 | Morpheme | LSTM | LSTM | 20 | 20 | 64 | 5 | 0.0782 | Imbalance(1:9) | 0.9198 | 0.8437 | 0.8801 |
| 1 | 03_tkb_lstm_lstm_md20_ms20_bc64_tr5 | BPE | LSTM | LSTM | 20 | 20 | 64 | 5 | 0.0846 | Imbalance(1:9) | 0.9058 | 0.8345 | 0.8687 |
| 3 | 03_tkm_bilstm_boe_md20_ms20_bc64_tr5 | Morpheme | BiLSTM | BOE | 20 | 20 | 64 | 5 | 0.1694 | Imbalance(1:9) | 0.7600 | 0.6823 | 0.7191 |
| 1 | 03_tkb_bilstm_boe_md20_ms20_bc64_tr5 | BPE | BiLSTM | BOE | 20 | 20 | 64 | 5 | 0.1658 | Imbalance(1:9) | 0.7739 | 0.6609 | 0.7129 |
| 1 | 03_tkm_bilstm_lstm_md20_ms20_bc64_tr5 | Morpheme | BiLSTM | LSTM | 20 | 20 | 64 | 5 | 0.0773 | Imbalance(1:9) | 0.9390 | 0.8335 | 0.8831 |
| 1 | 03_tkb_bilstm_lstm_md20_ms20_bc64_tr5 | BPE | BiLSTM | LSTM | 20 | 20 | 64 | 5 | 0.0808 | Imbalance(1:9) | 0.8941 | 0.8539 | 0.8736 |

모델 별 HPO 결과는 별도로 활용하지 않으므로 제외.

### Test dataset performance
| Experiments Name | Testset | Test Precision | Test Recall | Test F1| Test AUC |
| :---: | :---: | :---: | :---: | :---: | :---: |
| 03_tkm_boe_boe_md20_ms20_bc64_tr5 (03) | Imbalance (04.01) | 0.4286 | 0.2950 | 0.3495 | 0.8510 |
| 03_tkb_boe_boe_md20_ms20_bc64_tr5 (03) | Imbalance (04.01) | 0.4253 | 0.2722 | 0.3319 | 0.8371 |
| 03_tkm_boe_lstm_md20_ms20_bc64_tr5 (03) | Imbalance (04.01) | 0.7725 | 0.5478 | 0.6410 | 0.9288 |
| 03_tkb_boe_lstm_md20_ms20_bc64_tr5 (03) | Imbalance (04.01) | 0.7463 | 0.5644 | 0.6427 | 0.9289 |
| 03_tkm_lstm_boe_md20_ms20_bc64_tr5 (03) | Imbalance (04.01) | 0.5740 | 0.3490 | 0.4341 | 0.8559 |
| 03_tkb_lstm_boe_md20_ms20_bc64_tr5 (03) | Imbalance (04.01) | 0.4514 | 0.3636 | 0.4028 | 0.8455 |
| 03_tkm_lstm_lstm_md20_ms20_bc64_tr5 (03) | Imbalance (04.01) | 0.7724 | 0.5852 | 0.6659 | 0.9346 |
| 03_tkb_lstm_lstm_md20_ms20_bc64_tr5 (03) | Imbalance (04.01) | 0.7524 | 0.5873 | 0.6597 | 0.9365 |
| 03_tkm_bilstm_boe_md20_ms20_bc64_tr5 (03) | Imbalance (04.01) | 0.4444 | 0.4093 | 0.4261 | 0.8565 |
| 03_tkb_bilstm_boe_md20_ms20_bc64_tr5 (03) | Imbalance (04.01) | 0.4402 | 0.4079 | 0.4234 | 0.8496 |
| 03_tkm_bilstm_lstm_md20_ms20_bc64_tr5 (03) | Imbalance (04.01) | 0.8164 | 0.5852 | 0.6817 | 0.9361 |
| 03_tkb_bilstm_lstm_md20_ms20_bc64_tr5 ((03) | Imbalance (04.01) | 0.7178 | 0.5990 | 0.6531 | 0.9350 |

### Test dataset performance (check data drift)
| Experiments Name | Testset | Test Precision | Test Recall | Test F1| Test AUC |
| :---: | :---: | :---: | :---: | :---: | :---: |
| 03_tkm_boe_boe_md20_ms20_bc64_tr5 (03) | Imbalance (06.01) | 0.0461 | 0.3580 | 0.0817 | 0.8904 |
| 03_tkb_boe_boe_md20_ms20_bc64_tr5 (03) | Imbalance (06.01) | 0.0513 | 0.3402 | 0.0892 | 0.8793 |
| 03_tkm_boe_lstm_md20_ms20_bc64_tr5 (03) | Imbalance (06.01) | 0.1796 | 0.6627 | 0.2826 | 0.9582 |
| 03_tkb_boe_lstm_md20_ms20_bc64_tr5 (03) | Imbalance (06.01) | 0.1484 | 0.6686 | 0.2429 | 0.9569 |
| 03_tkm_lstm_boe_md20_ms20_bc64_tr5 (03) | Imbalance (06.01) | 0.0770 | 0.4112 | 0.1297 | 0.8972 |
| 03_tkb_lstm_boe_md20_ms20_bc64_tr5 (03) | Imbalance (06.01) | 0.0470 | 0.4053 | 0.0843 | 0.8801 |
| 03_tkm_lstm_lstm_md20_ms20_bc64_tr5 (03) | Imbalance (06.01) | 0.1704 | 0.7219 | 0.2757 | 0.9643 |
| 03_tkb_lstm_lstm_md20_ms20_bc64_tr5 (03) | Imbalance (06.01) | 0.1543 | 0.7041 | 0.2532 | 0.9591 |
| 03_tkm_bilstm_boe_md20_ms20_bc64_tr5 (03) | Imbalance (06.01) | 0.0478 | 0.4763 | 0.0869 | 0.9048 |
| 03_tkb_bilstm_boe_md20_ms20_bc64_tr5 (03) | Imbalance (06.01) | 0.0483 | 0.4675 | 0.0876 | 0.8921 |
| 03_tkm_bilstm_lstm_md20_ms20_bc64_tr5 (03) | Imbalance (06.01) | 0.2164 | 0.6864 | 0.3291 | 0.9622 |
| 03_tkb_bilstm_lstm_md20_ms20_bc64_tr5 ((03) | Imbalance (06.01) | 0.1423 | 0.7012 | 0.2365 | 0.9603 |


### Balance(1:1) dataset (Approach 1)

| Experiments Name | Tokenize | Sent. Encoding | Dialg. Encoding | Max Sent. Length | Max Dialg. Length | Batch Size | Trials | Val. Accuracy | Testset | Test Accuray | Test F1|
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| stn_tkm_boe_boe_md20_ms20_bc32_tr10 | Morpheme | BOE | BOE | 20 | 20 | 32 | 10 | 0.8356 | Balance | 0.8368 | 0.8419 |
| stn_tkb_boe_boe_md20_ms20_bc32_tr10 | BPE | BOE | BOE | 20 | 20 | 32 | 10 | 0.8226 | Balance | 0.8152 | 0.8208 |
| tkm_boe_lstm_md20_ms20_bc32_tr10 | Morpheme | BOE | LSTM | 20 | 20 | 32 | 10 | 0.9162 | Balance | 0.9176 | 0.9169 |
| tkb_boe_lstm_md20_ms20_bc32_tr10 | BPE | BOE | LSTM | 20 | 20 | 32 | 10 | 0.9085 | Balance | 0.9076 | 0.9080 |
| tkm_lstm_boe_md20_ms20_bc32_tr10 | Morpheme | LSTM | BOE | 20 | 20 | 32 | 10 | 0.8450 | Balance | 0.8429 | 0.8399 |
| tkb_lstm_boe_md20_ms20_bc32_tr10 | BPE | LSTM | BOE | 20 | 20 | 32 | 10 | 0.8338 | Balance | 0.8251 | 0.8289 |
| tkm_lstm_lstm_md20_ms20_bc32_tr10 | Morpheme | LSTM | LSTM | 20 | 20 | 32 | 10 | 0.9236 | Balance | 0.9240 | 0.9234 |
| tkb_lstm_lstm_md20_ms20_bc32_tr10 | BPE | LSTM | LSTM | 20 | 20 | 32 | 10 | 0.9153 | Balance | 0.9095 | 0.9087 |
| tkm_bilstm_boe_md20_ms20_bc32_tr10 | Morpheme | BiLSTM | BOE | 20 | 20 | 32 | 10 | 0.8452 | Balance | 0.8557 | 0.8563 |
| tkb_bilstm_boe_md20_ms20_bc32_tr10 | BPE | BiLSTM | BOE | 20 | 20 | 32 | 10 | 0.84 | Balance | 0.8389 | 0.8407 |
| stn_tkm_bilstm_lstm_md20_ms20_bc32_tr10 | Morpheme | BiLSTM | LSTM | 20 | 20 | 32 | 10 | 0.9254 | Balance | 0.9303 | 0.9295 |
| stn_tkb_bilstm_lstm_md20_ms20_bc32_tr10 | BPE | BiLSTM | LSTM | 20 | 20 | 32 | 10 | 0.9204 | Balance | 0.9211 | 0.9185 |

| Experiments Name | Testset | Test Accuray | Test Precision | Test Recall | Test F1|
| :---: | :---: | :---: | :---: | :---: | :---: |
| stn_tkm_boe_boe_md20_ms20_bc8_tr10 (04~05) | Imbalance (06.01) | 0.8047 | 0.0072 | 0.7722 | 0.0142 |
| stn_tkb_boe_boe_md20_ms20_bc8_tr10 (04~05) | Imbalance (06.01) | 0.7948 | 0.0069 | 0.7811 | 0.0137 |
| tkm_boe_lstm_md20_ms20_bc8_tr10 (04~05) | Imbalance (06.01) | 0.9391 | 0.0240 | 0.8136 | 0.0466 |
| tkb_boe_lstm_md20_ms20_bc8_tr10 (04~05) | Imbalance (06.01) | 0.9197 | 0.0186 | 0.8314 | 0.0365 |
| tkm_lstm_boe_md20_ms20_bc8_tr10 (04~05) | Imbalance (06.01) | 0.8627 | 0.0094 | 0.7071 | 0.0185 |
| tkb_lstm_boe_md20_ms20_bc8_tr10 (04~05) | Imbalance (06.01) | 0.8157 | 0.0073 | 0.7367 | 0.0144 |
| tkm_lstm_lstm_md20_ms20_bc8_tr10 (04~05) | Imbalance (06.01) | 0.9422 | 0.0252 | 0.8136 | 0.0489 |
| tkb_lstm_lstm_md20_ms20_bc8_tr10 (04~05) | Imbalance (06.01) | 0.9329 | 0.0211 | 0.7870 | 0.0411 |
| tkm_bilstm_boe_md20_ms20_bc8_tr10 (04~05) | Imbalance (06.01) | 0.8549 | 0.0097 | 0.7781 | 0.0192 |
| tkb_bilstm_boe_md20_ms20_bc8_tr10 (04~05) | Imbalance (06.01) | 0.8469 | 0.0089 | 0.7544 | 0.0177 |
| stn_tkm_bilstm_lstm_md20_ms20_bc8_tr10 (04~05) | Imbalance (06.01) | 0.9431 | 0.0262 | 0.8343 | 0.0509 |
| stn_tkb_bilstm_lstm_md20_ms20_bc8_tr10 (04~05) | Imbalance (06.01) | 0.9627 | 0.0375 | 0.7870 | 0.0717 |

## Jamo CNN model
### Imbalance(1:9) dataset (Approach 2)

| Best Trial | Experiments Name | Tokenize | Dialg. Encoding | Max Sent. Length | Max Dialg. Length | Batch Size | Trials | Val. Loss | Testset | Test PR | Test RC | Test F1 |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 4 | 03_tkj_cnn_md20_ms20_bc128_tr10 | Jamo | CNN | 20 | 20 | 64 | 128 | 0.1593 | Imbalance(1:9) | 0.8791 | 0.6088 | 0.7194 |

### Test dataset performance
| Experiments Name | Testset | Test Precision | Test Recall | Test F1| Test AUC |
| :---: | :---: | :---: | :---: | :---: | :---: |
| 03_tkj_cnn_md20_ms20_bc128_tr10 (03) | Imbalance (04.01) | 0.6510 | 0.3553 | 0.4597 | 0.8580 |

### Test dataset performance (check data drift)
| Experiments Name | Testset | Test Precision | Test Recall | Test F1| Test AUC |
| :---: | :---: | :---: | :---: | :---: | :---: |
| 03_tkj_cnn_md20_ms20_bc64_tr2 (03) | Imbalance (06.01) | 0.1263 | 0.4349 | 0.1957 | 0.8803 |


## Token Transformer model (n_head 8, n_layer 8)
### Imbalance(1:9) dataset (Approach 2)
03_tkm_tf_bc64_lr2e-5_wm10000_tr5(n_head 8, n_layer 10), 03_tkb_tf_bc64_lr2e-5_wm10000_tr10(n_head 8, n_layer 8)

| Best Trial | Experiments Name | Tokenize | Dialg. Encoding | Max Length | Batch Size | Trials | Val. Loss | Testset | Test PR | Test RC | Test F1 |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 7 | 03_tkm_tf_bc64_lr2e-5_wm10000_tr5 (03) | Morpheme | Transformer | 512 | 64 | 5 | 0.1021 | Imbalance(1:9) | 0.9239 | 0.7692 | 0.8395 |
| 8 | 03_tkb_tf_bc64_lr2e-5_wm10000_tr10 (03) | BPE | Transformer | 512 | 64 | 5 | 0.1156 | Imbalance(1:9) | 0.8845 | 0.7354 | 0.8031 |

### Test dataset performance
| Experiments Name | Testset | Test Precision | Test Recall | Test F1| Test AUC |
| :---: | :---: | :---: | :---: | :---: | :---: |
| 03_tkm_tf_bc64_lr2e-5_wm10000_tr5 (03) | Imbalance (04.01) | 0.7881 | 0.4765 | 0.5939 | 0.9096 |
| 03_tkb_tf_bc64_lr2e-5_wm10000_tr10 (03) | Imbalance (04.01) | 0.7056 | 0.4564 | 0.5542 | 0.8883 |

### Test dataset performance (check data drift)
| Experiments Name | Testset | Test Precision | Test Recall | Test F1| Test AUC |
| :---: | :---: | :---: | :---: | :---: | :---: |
| 03_tkm_tf_bc64_lr2e-5_wm10000_tr5 (03) | Imbalance (06.01) | 0.1994 | 0.5947 | 0.2987 | 0.9431 |
| 03_tkb_tf_bc64_lr2e-5_wm10000_tr10 (03) | Imbalance (06.01) | 0.1485 | 0.5740 | 0.2360 | 0.9301 |

## BERT model
### Imbalance(1:9) dataset (Approach 2)
| Experiments Name | Tokenize | Dialg. Encoding | Max Length | Batch Size | Testset | Test PR | Test RC | Test F1 |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 03_tkm_mbert_bc16_lr2e-5_wm10000 (03) | BERT | BERT | 512 | 16 | Imbalance(1:9) | 0.8515 | 0.8202 | 0.8356 |
| 03_tkm_kobert_bc16_lr2e-5_wm10000 (03) | KoBERT | KoBERT | 512 | 16 | Imbalance(1:9) | 0.5424 | 0.0327 | 0.0617 |
| 03_tkm_kcbert_bc16_lr2e-5_wm10000 (03) | KcBERT | KcBERT | 300 | 16 | Imbalance(1:9) | 0.9103 | 0.8498 | 0.8790 |

### Test dataset performance
| Experiments Name | Testset | Test Precision | Test Recall | Test F1| Test AUC |
| :---: | :---: | :---: | :---: | :---: | :---: |
| 03_tkm_mbert_bc16_lr2e-5_wm10000 (03) | Imbalance (04.01) | 0.6915 | 0.5602 | 0.6190 | 0.7766 |
| 03_tkm_kobert_bc16_lr2e-5_wm10000 (03) | Imbalance (04.01) | 0.2000 | 0.0145 | 0.0271 | 0.5064 |
| 03_tkm_kcbert_bc16_lr2e-5_wm10000 (03) | Imbalance (04.01) | 0.7606 | 0.5963 | 0.6685 | 0.7955 |

### Test dataset performance (check data drift)
| Experiments Name | Testset | Test Precision | Test Recall | Test F1| Test AUC |
| :---: | :---: | :---: | :---: | :---: | :---: |
| 03_tkm_mbert_bc16_lr2e-5_wm10000 (03) | Imbalance (06.01) | 0.1286 | 0.6775 | 0.2161 | 0.8346 |
| 03_tkm_kobert_bc16_lr2e-5_wm10000 (03) | Imbalance (06.01) | 0.0073 | 0.0059 | 0.0065 | 0.5022 |
| 03_tkm_kcbert_bc16_lr2e-5_wm10000 (03) | Imbalance (06.01) | 0.1718 | 0.7160 | 0.2770 | 0.8548 |