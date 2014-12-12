# ([[Python]]) pylearn2

pylearn2導入メモ

## python make_dataset.pyで load() takes no keyword arguments
pylearn2/datasets/cifar10.pyの

'''Python
dict = cPickle.load(fo, encoding='latin-1')
'''

の第二引数がPython3向けの記述だそうでPython2の場合は不要なので削る。
ticketが出てるのでじきにエラーも出なくなる筈。



