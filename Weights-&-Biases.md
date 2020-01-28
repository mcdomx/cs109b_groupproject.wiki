Weights & Biases is an excellent tool to support training by running a series of alternate parameters on your models and logging the results.  Wandb makes it easy to fine the best parameters and recall them to train your final model with.

The project page is at https://app.wandb.ai/mcdomx/cs109b_groupproject

Install and Setup:<br>
`pip install --upgrade wandb`<br>
`wandb login <wandb token>` (visit project page and login)<br>

Include WANDB in Training Script:<br>

`import wandb`<br>
`wandb.init(project="cs109b_groupproject")`<br>
<br>
 `... model instantiation code ...`<br>
<br>
`# Log metrics with wandb`<br>
`for _ in range(num_epochs):`<br>
`  train_model()`<br>
`  loss = calulate_loss()`<br>
`  wandb.log({"Loss": loss})`<br>
<br>
`# Save model to wandb`<br>
`np.save("weights", weights)`<br>
`wandb.save("weights.npy")`<br>

<br>
Execute training script as normal.  Additional wandb logging entries will be displayed.