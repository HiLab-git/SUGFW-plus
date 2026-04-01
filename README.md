
# "SUGFW+: A SAM-based Uncertainty-guided Feature Weighting Framework for SAM Active Adaptation"

## 0. 



## 1. Environment
```sh
conda create -n SUGFW+ python=3.10 
pip3 install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu124
cd SUGFW+
pip install -e . 
```

## 2. Dataset and Preprocessing
### 2.1 Download sam checkpoint
```sh
cd ./checkpoint
wget https://dl.fbaipublicfiles.com/segment_anything/sam_vit_b_01ec64.pth
```

### 2.2 Download data
Click [Promise12](https://promise12.grand-challenge.org/Home/), [UTAH](https://www.cardiacatlas.org/atriaseg2018-challenge/), [MSD Liver](http://medicaldecathlon.com/), and [ISIC 2018](https://challenge.isic-archive.com/data/#2018) to download datasets and place them at ./data/{datasets}/raw. 
```sh
cd ./preprocessing
python {Dataset}_pre.py
python {Dataset}_csv.py
```

## 3. SUGFW+ WorkFlow
### 3.1 Obtain uncertainty
```sh
cd ./UC-SAM
bash command get_un_Promise12.sh
python get_avg_un.py 
python select_samples.py
```

### 3.2  Training & Inference
```sh
cd ./MA-SAM-un
bash command/Promise12/run_my.sh
```


## Citation 
```bash

```