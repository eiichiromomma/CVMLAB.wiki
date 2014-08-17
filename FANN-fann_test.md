# ([[FANN]]) fann_test*

# fann_test
入力に対してテストを行なうと共に終了条件をセットする。

      FANN_EXTERNAL fann_type * FANN_API fann_test( struct  fann  * ann,
        fann_type  * input,
        fann_type  * desired_output )

ネットワークの保持する二乗誤差を更新するがネットワークの中身は弄らない。


# fann_test_data
学習データのテストを行ない二乗誤差を求める。

      FANN_EXTERNAL float FANN_API fann_test_data( struct  fann  * ann,
       struct  fann_train_data  * data )

この関数はネットワークの二乗誤差や失敗ビットを更新する。
