# Processing flow
[patch.py](https://github.com/TenteEEEE/quiche_pantie_patch/blob/master/patch.py) loads a [model](https://github.com/TenteEEEE/quiche_pantie_patch/tree/master/src/models) which is based on [patcher class](https://github.com/TenteEEEE/quiche_pantie_patch/wiki/Patcher-Class).  
The workflow depends on the mode of the patch.py

## json mode
Patcher class handles **kwargs from the patch.py.  
You can define the variable by modifying favorite.json.  
All the variables through to **kwargs, so you just define a process to handle it in the model.  
[quiche.py](https://github.com/TenteEEEE/quiche_pantie_patch/blob/master/src/models/quiche.py) is a good example of overwriting of the patcher class.  
If you can understand it, [anna.py](https://github.com/TenteEEEE/quiche_pantie_patch/blob/master/src/models/anna.py) may help to understand how to make your own model.

## Interactive mode
In interactive mode, we cannot get **kwargs from users.  
We must treat the arguments by ourself.  
I prepared "ask" method in the patcher class.  
It can ask yes/no to users, and the return value is boolean.  
Please utilize it.

