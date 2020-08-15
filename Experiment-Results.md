# Hyperparameter Optimization

## Token model

| Experiments Name | Sentence Split | Tokenize | Sent. Encoding | Dialg. Encoding | Max Sent. Length | Max Dialg. Length | Batch Size | Trials | VAl. Accuracy |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| st_tkm_bilstm_lstm_md20_ms20_bc8_tr10 | Split | Morpheme | BOE | BOE | 20 | 20 | 8 | 10 | 0.9261 |
| stn_tkm_bilstm_lstm_md20_ms20_bc8_tr10 | None | Morpheme | BOE | BOE | 20 | 20 | 8 | 10 | 0.9288 |
| st_tkb_bilstm_lstm_md20_ms20_bc8_tr10 | Split | BPE | BOE | BOE | 20 | 20 | 8 | 10 | 0.9170 |
| stn_tkb_bilstm_lstm_md20_ms20_bc8_tr10 | None | BPE | BOE | BOE | 20 | 20 | 8 | 10 | 0.9201 |
| st_tkm_boe_boe_md20_ms20_bc8_tr10 | Split | Morpheme | BOE | LSTM | 20 | 20 | 8 | 10 | 0.8429 |
| stn_tkm_boe_boe_md20_ms20_bc8_tr10 | None | Morpheme | BOE | LSTM | 20 | 20 | 8 | 10 | 0.8424 |
| st_tkb_boe_boe_md20_ms20_bc8_tr10 | Split | BPE | BOE | BOE | 20 | 20 | 8 | 10 | 0.83 |
| stn_tkb_boe_boe_md20_ms20_bc8_tr10 | None | BPE | BOE | BOE | 20 | 20 | 8 | 10 | 0.8322 |

| Experiments Name | Best Trial | VAl. Accuracy | dialogue_encoder_hidden_dim | dialogue_encoder_output_dropout | discriminator_dropout | discriminator_hidden_dim | embedding_dropout | is_buyer_embedding_dim | sentence_encoder_hidden_dim | sentence_encoder_output_dropout | token_embedding_dim |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| st_tkm_bilstm_lstm_md20_ms20_bc8_tr10 | 7 | 0.9261 | 256 | 0.0143 | 0.0613 | 256 | 0.4761 | 32 | 256 | 0.1503 | 150 |
| stn_tkm_bilstm_lstm_md20_ms20_bc8_tr10 | 0 | 0.9288 | 512 | 0.2964 | 0.0388 | 512 | 0.3395 | 32 | 256 | 0.4805 | 150 |
| st_tkb_bilstm_lstm_md20_ms20_bc8_tr10 | 4 | 0.9170 | 512 | 0.3940 | 0.2948 | 256 | 0.2128 | 64 | 256 | 0.4729 | 150 |
| stn_tkb_bilstm_lstm_md20_ms20_bc8_tr10 | 9 | 0.9201 | 256 | 0.2811 | 0.2865 | 256 | 0.3093 | 64 | 256 | 0.3834 | 300 |
| Sub-Optimal |  |  | 256 | 0.15 | 0.1 | 256 | 0.3 | 32 | 256 | 0.3 | 150 |
| st_tkm_boe_boe_md20_ms20_bc8_tr10 | 1 | 0.8429 |  | 0.2023 | 0.0492 | 512 | 0.4768 | 32 |  | 0.1225 | 300 |
| stn_tkm_boe_boe_md20_ms20_bc8_tr10 | 8 | 0.8424 |  | 0.3910 | 0.0193 | 256 | 0.3122 | 32 |  | 0.1128 | 300 |
| st_tkb_boe_boe_md20_ms20_bc8_tr10 | 2 | 0.83 |  | 0.4976 | 0.2127 | 512 | 0.0718 | 32 |  | 0.1304 | 300 |
| stn_tkb_boe_boe_md20_ms20_bc8_tr10 | 6 | 0.8322 |  | 0.0353 | 0.2581 | 512 | 0.3407 | 32 |  | 0.3565 | 300 |

