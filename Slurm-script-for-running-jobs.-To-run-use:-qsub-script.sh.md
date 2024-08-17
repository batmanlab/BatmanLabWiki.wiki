```bash
#!/bin/bash -l

#$ -N cnn        # Give job a name
#$ -o /restricted/projectnb/batmanlab/shawn24/PhD/Multimodal-mistakes-debug/src/psc_logs/breast/classification_Embed/cnn_fold0/fold0_b5_det_diag_$JOB_ID_$JOB_NAME.out       # File name for the stdout output of the job.

#$ -P batmanlab      # Specify the SCC project name you want to use
#$ -l h_rt=48:00:00  # Specify the hard time limit for the job
#$ -pe omp 8        # Number of cores
#$ -l gpus=1        # Number of GPUs
#$ -l gpu_c=7.0     # GPU Compute capacity

#$ -j y            # Merge the error and output streams into a single file
#$ -m bea          # The batch system sends an email to you. The possible values are – when the job begins (b), ends (e), is aborted (a), is suspended (s),
                   # or never (n) – default.

pwd
hostname
date

CURRENT=$(date +"%Y-%m-%d_%T")
slurm_output_train1=/restricted/projectnb/batmanlab/shawn24/PhD/Multimodal-mistakes-debug/src/psc_logs/breast/classification_Embed/cnn_fold0/fold0_b5_det_diag_$CURRENT_$JOB_NAME.out

echo $CURRENT
echo  Mammo-clip

# Load your environment and run the job
module load miniconda/23.1.0
module load python3/3.8
conda activate /restricted/projectnb/batmanlab/shawn24/breast_clip_rtx_6000

python /restricted/projectnb/batmanlab/shawn24/PhD/Multimodal-mistakes-debug/src/codebase/train_classifier_RSNA.py \
  --data-dir '/restricted/projectnb/batmanlab/shared/Data/RSNA_Breast_Imaging/Dataset' \
  --img-dir 'External/EMBED/images_png_psc' \
  --csv-file 'External/EMBED/Embed_classification_diagnostic_data_wo_dup_folds.csv' \
  --dataset 'Embed' --arch 'tf_efficientnet_b5_ns-detect' --epochs 20 --batch-size 6 --num-workers 0 \
  --print-freq 10000 --log-freq 500 --running-interactive 'n' \
  --lr 5.0e-5 --weighted-BCE 'y' --balanced-dataloader 'n'  --n_folds 1  --label "cancer" >$slurm_output_train1

```


  