```
python manage.py 匯出Kaldi格式資料  --資料夾 tw01test 臺語 ~/s5c-tw01
```

```
time python manage.py 轉Kaldi音節fst 閩南語 ~/s5c-tw01/data/train_nodev/text  ~/s5c-tw01
time python manage.py 轉Kaldi音節text 閩南語 ~/s5c-tw01/data/train_dev ~/s5c-tw01/data/train_dev_free
```
```
cat exp/tri4/decode_free_syllable_train_free_tw01test/wer_* |grep WER |./utils/best_wer.sh
```