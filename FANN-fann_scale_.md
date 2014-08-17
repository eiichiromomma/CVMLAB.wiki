# ([[FANN]]) fann_scale_*

# fann_scale_output_train_data
出力を任意のレンジにスケーリングする。

      FANN_EXTERNAL void FANN_API fann_scale_output_train_data(
          struct  fann_train_data  * train_data,
           fann_type   new_min,
           fann_type   new_max
      )

# fann_scale_train_data
入力と出力を任意のレンジにスケーリングする。

      FANN_EXTERNAL void FANN_API fann_scale_train_data(
          struct  fann_train_data  * train_data,
           fann_type   new_min,
           fann_type   new_max
      )

# fann_scale_input_train_data
入力を任意のレンジにスケーリングする。

      FANN_EXTERNAL void FANN_API fann_scale_input_train_data(
          struct  fann_train_data  * train_data,
           fann_type   new_min,
           fann_type   new_max
      )
