Weights & Biases is an excellent tool to support training by running a series of alternate parameters on your models and logging the results.  Wandb makes it easy to fine the best parameters and recall them to train your final model with.

The project page is at https://app.wandb.ai/mcdomx/cs109b_groupproject

Install and Setup:<br>
`pip install --upgrade wandb`<br>
`run = wandb login <wandb token>` (visit project page and login)<br>
`run.<model parameter> = XX` (e.g. `run.batch_size = 64`)<br>

Include WANDB in Training Script:<br>

`import wandb`<br>
`from wandb.keras import WandbCallback`<br>
`wandb.init(project="cs109b_groupproject")`<br>
<br>
 `... model instantiation code ...`<br>
<br>
`# Log metrics with wandb`<br>
`model.fit(X_train, y_train, validationData=(X_test, y_test)
   epochs=config.epochs, callbacks=[WandbCallback()])`<br>
<br>
`# Save model to wandb`<br>
`model.save(os.path.join(wandb.run.dir, "model.h5"))`<br>

<br>
Execute training script as normal.  Additional wandb logging entries will be displayed.