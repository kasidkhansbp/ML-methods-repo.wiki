
# ValueError: Using a target size (torch.Size([64])) that is different to the input size (torch.Size([64, 1])) is deprecated. Please ensure they have the same size.

How to resolve this kind of error?
https://stackoverflow.com/questions/57798033/valueerror-target-size-torch-size16-must-be-the-same-as-input-size-torch

# Error related to memory issues

MemoryError: Unable to allocate 173. GiB for an array with shape (2728921, 8533) and data type int64

https://stackoverflow.com/questions/57507832/unable-to-allocate-array-with-shape-and-data-type

# Error related to looping

ValueError: too many values to unpack (expected 2)

Here data_train is a pd object contains meta data
def create_dataSet(train_data):
    # get the image id and labels
    data = []
    for i, data in train_data:
        image_id, label = data.iloc[i]['image_id'], data.iloc[index]['i']
        # load the image into an array. Does it have to be any particular format.
        image_path = os.path.join('Data', 'images', image_id)
        image = mpimg.imread(image_path)
        data.append(image,label)
        break
    return data

ValueError Traceback (most recent call last)<ipython-input-9-95af50f51c0b> in <module>----> 1 x =create_dataSet(train_data)<ipython-input-8-2cc710ee2218> in create_dataSet(train_data) ** *2*     # get the image id and labels *3*     data = []----> 4     for i, data in train_data: *5*         image_id, label = data.iloc[i]['image_id'], data.iloc[index]['i'] *6*         # load the image into an array. Does it have to be any particular format.ValueError: too many values to unpack (expected 2)    


https://stackoverflow.com/questions/44241453/python-valueerror-too-many-values-to-unpack-expected-2


# OSError: [Errno 12] Cannot allocate memory

https://stackoverflow.com/questions/1367373/python-subprocess-popen-oserror-errno-12-cannot-allocate-memory


# ValueError: too many dimensions 'str'

issues with split function where I was not givng in correct parameters

# KeyError: 6

https://stackoverflow.com/questions/50307707/convert-pandas-dataframe-to-pytorch-tensor


# raise TypeError('pic should be PIL Image or ndarray. Got {}'.format(type(pic)))

https://github.com/tomguluson92/PRNet_PyTorch/issues/11
use transforms.ToPILImage(), before transforms.ToTensor(), because tranform.ToTensor excepts PILImages only.


# raise TypeError('Input tensor should be a float tensor. Got {}.'.format(tensor.dtype))

Incorrect usage of tr


# RuntimeError: output with shape [1, 244, 244] doesn't match the broadcast shape [3, 244, 244]

This error occurs when images are in grey scale and we are using 
mean=[0.485, 0.456, 0.406]
std=[0.229, 0.224, 0.225] for Pytorch transform
transforms.Normalize(std, mean))

For grey images we should use
transforms.Normalize((0.5,), (0.5,))


# KeyError: Caught KeyError in DataLoader worker process 0.

Pytorch Custom Dataloader function "*getitem*" uses idx to retrieve data and my guess is, it know the range of idx from *len* function, ex: 0, till len(rows in dataset).
In my case, I already had a panda dataset (train_data) with idx as one of the column. When I randomly split it into X_train and X_test, few of the data rows were moved to X_test along with the idx.
Now, when I send X_train to the custom dataloader, it is trying to get row's image_id with an idx and that idx just happens to be in X_test dataset. This lead to error as keyerror: 16481 i.e row with idx=16481 is not present in the X_train dataset. It was moved to X_test during split.


# RuntimeError: 1only batches of spatial targets supported (3D tensors) but got targets of size: : [8]





# RuntimeError: Input type (torch.cuda.FloatTensor) and weight type (torch.FloatTensor) should be the same




# RuntimeError: mat1 and mat2 shapes cannot be multiplied (499712x244 and 256x1)

probably issue with Pytorch 1.9.* version. it is fixed in 1.10.*
https://discuss.pytorch.org/t/no-runtimeerror-mat1-and-mat2-shapes-cannot-be-multiplied-when-using-gpu/133150

