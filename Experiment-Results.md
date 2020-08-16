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

I0816 11:29:46.988137 139989554898816 find_best_trial.py:13] Load studies from sqlite:///optuna_studies.db
I0816 11:29:46.988281 139989554898816 find_best_trial.py:33] Find the best trial from study st_tkm_bilstm_lstm_md20_ms20_bc32_tr10.
I0816 11:29:47.027487 139989554898816 find_best_trial.py:37] Name: st_tkm_bilstm_lstm_md20_ms20_bc32_tr10
I0816 11:29:47.029462 139989554898816 find_best_trial.py:38] Direction: MAXIMIZE
I0816 11:29:47.046824 139989554898816 find_best_trial.py:41] Best trial: Trial #8
I0816 11:29:47.046942 139989554898816 find_best_trial.py:42] Score: 0.9228
I0816 11:29:47.047016 139989554898816 find_best_trial.py:43] ========== Hyperparameters ==========
I0816 11:29:47.047080 139989554898816 find_best_trial.py:45] dialogue_encoder_hidden_dim: 256
I0816 11:29:47.047147 139989554898816 find_best_trial.py:45] dialogue_encoder_output_dropout: 0.29365299762190067
I0816 11:29:47.047209 139989554898816 find_best_trial.py:45] discriminator_dropout: 0.42086154810514187
I0816 11:29:47.047264 139989554898816 find_best_trial.py:45] discriminator_hidden_dim: 512
I0816 11:29:47.047319 139989554898816 find_best_trial.py:45] embedding_dropout: 0.4074254674712428
I0816 11:29:47.047375 139989554898816 find_best_trial.py:45] is_buyer_embedding_dim: 32
I0816 11:29:47.047428 139989554898816 find_best_trial.py:45] sentence_encoder_hidden_dim: 256
I0816 11:29:47.047483 139989554898816 find_best_trial.py:45] sentence_encoder_output_dropout: 0.4338815872814183
I0816 11:29:47.047600 139989554898816 find_best_trial.py:45] token_embedding_dim: 150

I0816 11:29:54.370652 140690387076992 find_best_trial.py:13] Load studies from sqlite:///optuna_studies.db
I0816 11:29:54.370811 140690387076992 find_best_trial.py:33] Find the best trial from study stn_tkm_bilstm_lstm_md20_ms20_bc32_tr10.
I0816 11:29:54.408806 140690387076992 find_best_trial.py:37] Name: stn_tkm_bilstm_lstm_md20_ms20_bc32_tr10
I0816 11:29:54.410639 140690387076992 find_best_trial.py:38] Direction: MAXIMIZE
I0816 11:29:54.422771 140690387076992 find_best_trial.py:41] Best trial: Trial #5
I0816 11:29:54.422913 140690387076992 find_best_trial.py:42] Score: 0.9254666666666667
I0816 11:29:54.423021 140690387076992 find_best_trial.py:43] ========== Hyperparameters ==========
I0816 11:29:54.423115 140690387076992 find_best_trial.py:45] dialogue_encoder_hidden_dim: 256
I0816 11:29:54.423207 140690387076992 find_best_trial.py:45] dialogue_encoder_output_dropout: 0.22682454927383283
I0816 11:29:54.423300 140690387076992 find_best_trial.py:45] discriminator_dropout: 0.47613772893475964
I0816 11:29:54.423390 140690387076992 find_best_trial.py:45] discriminator_hidden_dim: 256
I0816 11:29:54.423483 140690387076992 find_best_trial.py:45] embedding_dropout: 0.48400495667089666
I0816 11:29:54.423592 140690387076992 find_best_trial.py:45] is_buyer_embedding_dim: 64
I0816 11:29:54.423697 140690387076992 find_best_trial.py:45] sentence_encoder_hidden_dim: 512
I0816 11:29:54.423804 140690387076992 find_best_trial.py:45] sentence_encoder_output_dropout: 0.08021086576750408
I0816 11:29:54.423904 140690387076992 find_best_trial.py:45] token_embedding_dim: 150

I0816 11:30:02.611127 140655555958656 find_best_trial.py:13] Load studies from sqlite:///optuna_studies.db
I0816 11:30:02.611293 140655555958656 find_best_trial.py:33] Find the best trial from study st_tkb_bilstm_lstm_md20_ms20_bc32_tr10.
I0816 11:30:02.650346 140655555958656 find_best_trial.py:37] Name: st_tkb_bilstm_lstm_md20_ms20_bc32_tr10
I0816 11:30:02.652796 140655555958656 find_best_trial.py:38] Direction: MAXIMIZE
I0816 11:30:02.665173 140655555958656 find_best_trial.py:41] Best trial: Trial #1
I0816 11:30:02.665321 140655555958656 find_best_trial.py:42] Score: 0.9138666666666667
I0816 11:30:02.665417 140655555958656 find_best_trial.py:43] ========== Hyperparameters ==========
I0816 11:30:02.665488 140655555958656 find_best_trial.py:45] dialogue_encoder_hidden_dim: 256
I0816 11:30:02.665606 140655555958656 find_best_trial.py:45] dialogue_encoder_output_dropout: 0.20835707013999566
I0816 11:30:02.665695 140655555958656 find_best_trial.py:45] discriminator_dropout: 0.02722458971828623
I0816 11:30:02.665753 140655555958656 find_best_trial.py:45] discriminator_hidden_dim: 512
I0816 11:30:02.665811 140655555958656 find_best_trial.py:45] embedding_dropout: 0.4594865806139313
I0816 11:30:02.665867 140655555958656 find_best_trial.py:45] is_buyer_embedding_dim: 32
I0816 11:30:02.665922 140655555958656 find_best_trial.py:45] sentence_encoder_hidden_dim: 512
I0816 11:30:02.665994 140655555958656 find_best_trial.py:45] sentence_encoder_output_dropout: 0.2713885659095192
I0816 11:30:02.666072 140655555958656 find_best_trial.py:45] token_embedding_dim: 300

I0816 11:30:10.362348 139707516446592 find_best_trial.py:13] Load studies from sqlite:///optuna_studies.db
I0816 11:30:10.362557 139707516446592 find_best_trial.py:33] Find the best trial from study stn_tkb_bilstm_lstm_md20_ms20_bc32_tr10.
I0816 11:30:10.402476 139707516446592 find_best_trial.py:37] Name: stn_tkb_bilstm_lstm_md20_ms20_bc32_tr10
I0816 11:30:10.404411 139707516446592 find_best_trial.py:38] Direction: MAXIMIZE
I0816 11:30:10.416345 139707516446592 find_best_trial.py:41] Best trial: Trial #4
I0816 11:30:10.416482 139707516446592 find_best_trial.py:42] Score: 0.9204
I0816 11:30:10.416583 139707516446592 find_best_trial.py:43] ========== Hyperparameters ==========
I0816 11:30:10.416654 139707516446592 find_best_trial.py:45] dialogue_encoder_hidden_dim: 256
I0816 11:30:10.416720 139707516446592 find_best_trial.py:45] dialogue_encoder_output_dropout: 0.26479050080653216
I0816 11:30:10.416788 139707516446592 find_best_trial.py:45] discriminator_dropout: 0.18398574978031407
I0816 11:30:10.416893 139707516446592 find_best_trial.py:45] discriminator_hidden_dim: 512
I0816 11:30:10.416967 139707516446592 find_best_trial.py:45] embedding_dropout: 0.35098452520590145
I0816 11:30:10.417038 139707516446592 find_best_trial.py:45] is_buyer_embedding_dim: 64
I0816 11:30:10.417094 139707516446592 find_best_trial.py:45] sentence_encoder_hidden_dim: 256
I0816 11:30:10.417167 139707516446592 find_best_trial.py:45] sentence_encoder_output_dropout: 0.18515678621828086
I0816 11:30:10.417240 139707516446592 find_best_trial.py:45] token_embedding_dim: 300

I0816 11:30:19.651339 140040877717376 find_best_trial.py:13] Load studies from sqlite:///optuna_studies.db
I0816 11:30:19.651499 140040877717376 find_best_trial.py:33] Find the best trial from study st_tkm_boe_boe_md20_ms20_bc32_tr10.
I0816 11:30:19.691919 140040877717376 find_best_trial.py:37] Name: st_tkm_boe_boe_md20_ms20_bc32_tr10
I0816 11:30:19.694149 140040877717376 find_best_trial.py:38] Direction: MAXIMIZE
I0816 11:30:19.706054 140040877717376 find_best_trial.py:41] Best trial: Trial #4
I0816 11:30:19.706222 140040877717376 find_best_trial.py:42] Score: 0.8333333333333334
I0816 11:30:19.706311 140040877717376 find_best_trial.py:43] ========== Hyperparameters ==========
I0816 11:30:19.706378 140040877717376 find_best_trial.py:45] dialogue_encoder_output_dropout: 0.14908050009250529
I0816 11:30:19.706441 140040877717376 find_best_trial.py:45] discriminator_dropout: 0.261632067110535
I0816 11:30:19.706536 140040877717376 find_best_trial.py:45] discriminator_hidden_dim: 256
I0816 11:30:19.706614 140040877717376 find_best_trial.py:45] embedding_dropout: 0.3461346297575482
I0816 11:30:19.706669 140040877717376 find_best_trial.py:45] is_buyer_embedding_dim: 32
I0816 11:30:19.706741 140040877717376 find_best_trial.py:45] sentence_encoder_output_dropout: 0.334054652554174
I0816 11:30:19.706834 140040877717376 find_best_trial.py:45] token_embedding_dim: 300

I0816 11:30:30.517748 139623017367424 find_best_trial.py:13] Load studies from sqlite:///optuna_studies.db
I0816 11:30:30.517936 139623017367424 find_best_trial.py:33] Find the best trial from study stn_tkm_boe_boe_md20_ms20_bc32_tr10.
I0816 11:30:30.557898 139623017367424 find_best_trial.py:37] Name: stn_tkm_boe_boe_md20_ms20_bc32_tr10
I0816 11:30:30.559836 139623017367424 find_best_trial.py:38] Direction: MAXIMIZE
I0816 11:30:30.571933 139623017367424 find_best_trial.py:41] Best trial: Trial #9
I0816 11:30:30.572058 139623017367424 find_best_trial.py:42] Score: 0.8356
I0816 11:30:30.572157 139623017367424 find_best_trial.py:43] ========== Hyperparameters ==========
I0816 11:30:30.572251 139623017367424 find_best_trial.py:45] dialogue_encoder_output_dropout: 0.47759242028150534
I0816 11:30:30.572338 139623017367424 find_best_trial.py:45] discriminator_dropout: 0.19822565720441532
I0816 11:30:30.572427 139623017367424 find_best_trial.py:45] discriminator_hidden_dim: 256
I0816 11:30:30.572576 139623017367424 find_best_trial.py:45] embedding_dropout: 0.3151171836355739
I0816 11:30:30.572663 139623017367424 find_best_trial.py:45] is_buyer_embedding_dim: 32
I0816 11:30:30.572757 139623017367424 find_best_trial.py:45] sentence_encoder_output_dropout: 0.25377948811752143
I0816 11:30:30.572886 139623017367424 find_best_trial.py:45] token_embedding_dim: 300

I0816 11:30:37.306968 140363893270400 find_best_trial.py:13] Load studies from sqlite:///optuna_studies.db
I0816 11:30:37.307145 140363893270400 find_best_trial.py:33] Find the best trial from study st_tkb_boe_boe_md20_ms20_bc32_tr10.
I0816 11:30:37.345139 140363893270400 find_best_trial.py:37] Name: st_tkb_boe_boe_md20_ms20_bc32_tr10
I0816 11:30:37.346903 140363893270400 find_best_trial.py:38] Direction: MAXIMIZE
I0816 11:30:37.358193 140363893270400 find_best_trial.py:41] Best trial: Trial #9
I0816 11:30:37.358350 140363893270400 find_best_trial.py:42] Score: 0.8210666666666666
I0816 11:30:37.358475 140363893270400 find_best_trial.py:43] ========== Hyperparameters ==========
I0816 11:30:37.358623 140363893270400 find_best_trial.py:45] dialogue_encoder_output_dropout: 0.2833043297188645
I0816 11:30:37.358707 140363893270400 find_best_trial.py:45] discriminator_dropout: 0.021523092993225246
I0816 11:30:37.358795 140363893270400 find_best_trial.py:45] discriminator_hidden_dim: 512
I0816 11:30:37.358896 140363893270400 find_best_trial.py:45] embedding_dropout: 0.2826654596146415
I0816 11:30:37.358982 140363893270400 find_best_trial.py:45] is_buyer_embedding_dim: 64
I0816 11:30:37.359071 140363893270400 find_best_trial.py:45] sentence_encoder_output_dropout: 0.4943294631627786
I0816 11:30:37.359154 140363893270400 find_best_trial.py:45] token_embedding_dim: 300

I0816 11:30:45.989226 140060955297664 find_best_trial.py:13] Load studies from sqlite:///optuna_studies.db
I0816 11:30:45.989399 140060955297664 find_best_trial.py:33] Find the best trial from study stn_tkb_boe_boe_md20_ms20_bc32_tr10.
I0816 11:30:46.028889 140060955297664 find_best_trial.py:37] Name: stn_tkb_boe_boe_md20_ms20_bc32_tr10
I0816 11:30:46.030752 140060955297664 find_best_trial.py:38] Direction: MAXIMIZE
I0816 11:30:46.043044 140060955297664 find_best_trial.py:41] Best trial: Trial #6
I0816 11:30:46.043164 140060955297664 find_best_trial.py:42] Score: 0.8226666666666667
I0816 11:30:46.043238 140060955297664 find_best_trial.py:43] ========== Hyperparameters ==========
I0816 11:30:46.043304 140060955297664 find_best_trial.py:45] dialogue_encoder_output_dropout: 0.0863976724107251
I0816 11:30:46.043365 140060955297664 find_best_trial.py:45] discriminator_dropout: 0.1801348679420658
I0816 11:30:46.043421 140060955297664 find_best_trial.py:45] discriminator_hidden_dim: 512
I0816 11:30:46.043476 140060955297664 find_best_trial.py:45] embedding_dropout: 0.34810090082066447
I0816 11:30:46.043537 140060955297664 find_best_trial.py:45] is_buyer_embedding_dim: 32
I0816 11:30:46.043613 140060955297664 find_best_trial.py:45] sentence_encoder_output_dropout: 0.13694747284109954
I0816 11:30:46.043668 140060955297664 find_best_trial.py:45] token_embedding_dim: 300