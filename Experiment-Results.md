# Hyperparameter Optimization

## Token model

| Experiments Name | Tokenize | Sent. Encoding | Dialg. Encoding | Max Sent. Length | Max Dialg. Length | Batch Size | Trials | Val. Accuracy | Testset | Test Accuray | Test F1|
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| stn_tkm_boe_boe_md20_ms20_bc8_tr10 | Morpheme | BOE | BOE | 20 | 20 | 32 | 10 | 0.8356 | Balance | 0.8368 | 0.8419 |
| stn_tkb_boe_boe_md20_ms20_bc8_tr10 | BPE | BOE | BOE | 20 | 20 | 32 | 10 | 0.8226 | Balance | 0.8152 | 0.8208 |
| tkm_boe_lstm_md20_ms20_bc8_tr10 | Morpheme | BOE | LSTM | 20 | 20 | 32 | 10 | 0.9162 | Balance | 0.9176 | 0.9169 |
| tkb_boe_lstm_md20_ms20_bc8_tr10 | BPE | BOE | LSTM | 20 | 20 | 32 | 10 | 0.9085 | Balance | 0.9076 | 0.9080 |
| tkm_lstm_boe_md20_ms20_bc8_tr10 | Morpheme | LSTM | BOE | 20 | 20 | 32 | 10 | 0.8450 | Balance | 0.8429 | 0.8399 |
| tkb_lstm_boe_md20_ms20_bc8_tr10 | BPE | LSTM | BOE | 20 | 20 | 32 | 10 | 0.8338 | Balance | 0.8251 | 0.8289 |
| tkm_lstm_lstm_md20_ms20_bc8_tr10 | Morpheme | LSTM | LSTM | 20 | 20 | 32 | 10 | 0.9236 | Balance | 0.9240 | 0.9234 |
| tkb_lstm_lstm_md20_ms20_bc8_tr10 | BPE | LSTM | LSTM | 20 | 20 | 32 | 10 | 0.9153 | Balance | 0.9095 | 0.9087 |
| tkm_bilstm_boe_md20_ms20_bc8_tr10 | Morpheme | BiLSTM | BOE | 20 | 20 | 32 | 10 | 0.8452 | Balance | 0.8557 | 0.8563 |
| tkb_bilstm_boe_md20_ms20_bc8_tr10 | BPE | BiLSTM | BOE | 20 | 20 | 32 | 10 | 0.84 | Balance | 0.8389 | 0.8407 |
| stn_tkm_bilstm_lstm_md20_ms20_bc8_tr10 | Morpheme | BiLSTM | LSTM | 20 | 20 | 32 | 10 | 0.9254 | Balance | 0.9303 | 0.9295 |
| stn_tkb_bilstm_lstm_md20_ms20_bc8_tr10 | BPE | BiLSTM | LSTM | 20 | 20 | 32 | 10 | 0.9204 | Balance | 0.9211 | 0.9185 |

| Experiments Name | Best Trial | VAl. Accuracy | dialogue_encoder_hidden_dim | dialogue_encoder_output_dropout | discriminator_dropout | discriminator_hidden_dim | embedding_dropout | is_buyer_embedding_dim | sentence_encoder_hidden_dim | sentence_encoder_output_dropout | token_embedding_dim |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Sub-Optimal |  |  | 256 | 0.15 | 0.1 | 256 | 0.3 | 32 | 256 | 0.3 | 150 |
| stn_tkm_boe_boe_md20_ms20_bc8_tr10 | 9 | 0.8356 |  | 0.4775 | 0.1982 | 256 | 0.3151 | 32 |  | 0.2537 | 300 |
| stn_tkb_boe_boe_md20_ms20_bc8_tr10 | 6 | 0.8226 |  | 0.0863 | 0.1801 | 512 | 0.3481 | 32 |  | 0.1369 | 300 |
| tkm_boe_lstm_md20_ms20_bc8_tr10 | 5 | 0.9162 | 512 | 0.0303 | 0.4412 | 512 | 0.1826 | 32 |  | 0.4483 | 150 |
| tkb_boe_lstm_md20_ms20_bc8_tr10 | 9 | 0.9085 | 256 | 0.1205 | 0.4422 | 256 | 0.4221 | 64 |  | 0.4855 | 150 |
| tkm_lstm_boe_md20_ms20_bc8_tr10 | 6 | 0.8450 |  | 0.3372 | 0.0266 | 256 | 0.1916 | 32 | 512 | 0.3321 | 300 |
| tkb_lstm_boe_md20_ms20_bc8_tr10 | 5 | 0.8338 |  | 0.4371 | 0.1897 | 512 | 0.2699 | 32 | 512 | 0.3545 | 300 |
| tkm_lstm_lstm_md20_ms20_bc8_tr10 | 2 | 0.9236 | 512 | 0.0404 | 0.3431 | 256 | 0.4475 | 32 | 256 | 0.0723 | 150 |
| tkb_lstm_lstm_md20_ms20_bc8_tr10 | 5 | 0.9153 | 512 | 0.0141 | 0.1804 | 256 | 0.1408 | 32 | 256 | 0.0611 | 150 |
| tkm_bilstm_boe_md20_ms20_bc8_tr10 | 2 | 0.8452 |  | 0.0495 | 0.3448 | 512 | 0.2990 | 64 | 256 | 0.1201 | 300 |
| tkb_bilstm_boe_md20_ms20_bc8_tr10 | 3 | 0.84 |  | 0.2192 | 0.4740 | 256 | 0.3483 | 64 | 512 | 0.4905 | 150 |
| stn_tkm_bilstm_lstm_md20_ms20_bc8_tr10 | 5 | 0.9254 | 256 | 0.2268 | 0.4761 | 256 | 0.4840 | 64 | 512 | 0.0802 | 150 |
| stn_tkb_bilstm_lstm_md20_ms20_bc8_tr10 | 4 | 0.9204 | 256 | 0.2647 | 0.1839 | 512 | 0.3509 | 64 | 256 | 0.1851 | 300 |

| Experiments Name | Testset | Test Accuray | Test Precision | Test Recall | Test F1|
| :---: | :---: | :---: | :---: | :---: | :---: |
| stn_tkm_boe_boe_md20_ms20_bc8_tr10 | Imbalance | 0.8047 | 0.0072 | 0.7722 | 0.0142 |
| stn_tkb_boe_boe_md20_ms20_bc8_tr10 | Imbalance | 0.7948 | 0.0069 | 0.7811 | 0.0137 |
| tkm_boe_lstm_md20_ms20_bc8_tr10 | Imbalance | 0.9391 | 0.0240 | 0.8136 | 0.0466 |
| tkb_boe_lstm_md20_ms20_bc8_tr10 | Imbalance | 0.9197 | 0.0186 | 0.8314 | 0.0365 |
| tkm_lstm_boe_md20_ms20_bc8_tr10 | Imbalance | 0.8627 | 0.0094 | 0.7071 | 0.0185 |
| tkb_lstm_boe_md20_ms20_bc8_tr10 | Imbalance | 0.8157 | 0.0073 | 0.7367 | 0.0144 |
| tkm_lstm_lstm_md20_ms20_bc8_tr10 | Imbalance | 0.9422 | 0.0252 | 0.8136 | 0.0489 |
| tkb_lstm_lstm_md20_ms20_bc8_tr10 | Imbalance | 0.9329 | 0.0211 | 0.7870 | 0.0411 |
| tkm_bilstm_boe_md20_ms20_bc8_tr10 | Imbalance | 0.8549 | 0.0097 | 0.7781 | 0.0192 |
| tkb_bilstm_boe_md20_ms20_bc8_tr10 | Imbalance | 0.8469 | 0.0089 | 0.7544 | 0.0177 |
| stn_tkm_bilstm_lstm_md20_ms20_bc8_tr10 | Imbalance | 0.9431 | 0.0262 | 0.8343 | 0.0509 |
| stn_tkb_bilstm_lstm_md20_ms20_bc8_tr10 | Imbalance | 0.9627 | 0.0375 | 0.7870 | 0.0717 |