# Hyperparameter Optimization

## Token model

| Experiments Name | Sentence Split | Tokenize | Sent. Encoding | Dialg. Encoding | Max Sent. Length | Max Dialg. Length | Batch Size | Trials | VAl. Accuracy |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| st_tkm_bilstm_lstm_md20_ms20_bc8_tr10 | Split | Morpheme | BiLSTM | LSTM | 20 | 20 | 8 | 10 | 0.9261 |
| stn_tkm_bilstm_lstm_md20_ms20_bc8_tr10 | None | Morpheme | BiLSTM | LSTM | 20 | 20 | 8 | 10 | 0.9288 |
| st_tkb_bilstm_lstm_md20_ms20_bc8_tr10 | Split | BPE | BiLSTM | LSTM | 20 | 20 | 8 | 10 | 0.9170 |
| stn_tkb_bilstm_lstm_md20_ms20_bc8_tr10 | None | BPE | BiLSTM | LSTM | 20 | 20 | 8 | 10 | 0.9201 |

| Experiments Name | VAl. Accuracy | dialogue_encoder_hidden_dim | dialogue_encoder_output_dropout | discriminator_dropout | discriminator_hidden_dim | embedding_dropout | is_buyer_embedding_dim | sentence_encoder_hidden_dim | sentence_encoder_output_dropout | token_embedding_dim |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| st_tkm_bilstm_lstm_md20_ms20_bc8_tr10 | 0.9261 | 256 | 0.0143 | 0.0613 | 256 | 0.4761 | 32 | 256 | 0.1503 | 150 |
| stn_tkm_bilstm_lstm_md20_ms20_bc8_tr10 | 0.9288 | 512 | 0.2964 | 0.0388 | 512 | 0.3395 | 32 | 256 | 0.4805 | 150 |
| st_tkb_bilstm_lstm_md20_ms20_bc8_tr10 | 0.9170 | 512 | 0.3940 | 0.2948 | 256 | 0.2128 | 64 | 256 | 0.4729 | 150 |
| stn_tkb_bilstm_lstm_md20_ms20_bc8_tr10 | 0.9201 | 256 | 0.2811 | 0.2865 | 256 | 0.3093 | 64 | 256 | 0.3834 | 300 |
| Sub-Optimal |  | 256 | 0.15 | 0.1 | 256 | 0.3 | 32 | 256 | 0.3 | 150 |
