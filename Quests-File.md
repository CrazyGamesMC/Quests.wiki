# Editing the Quests File
Every quest has settings and its QuestTasks
## Quest Settings
`DisplayName` - Change the Display Name <br />
`Lore` - Set the Lore <br />
`NeededQuests` - Insert here the Quests, that are needed to start the quest. Remember to use the QuestID, not the display name <br />
`HideIfUnlocked` - Hide the quest, if the player didnt unlock it yet. <br />
`Cooldown` - Set the cooldown, for reusing the quest <br />
`Costs` - How much should the player pay, to do the quest? <br />
`DoTasksInRow` - All the tasks need to be done in a row <br />
`RewardCommand` - This Command is executed by the Console as reward. <br />
`DisplayItem` - The Item, that serves as the quest icon <br />
`OnlyOnceDoable` - Sets, if the quest should only be doable once <br />
`MoneyReward` - Set the amount of Money, the user should get as reward. Note, that you should use Vault. <br />

## Task Settings
`TaskType` - Sets the Type of the Task <br />
`ProgressText` - What Text should be shown, when the player wants to know the progress. Note, that %progress% is replaced with the Quest Progress and %goal% is replaced with the amount, you should have to get the Task done <br />
`Amount` How often should the player achieve the TaskType? (e.g. How many blocks should be destroyed) <br />
`Specific` Add the specific tag to set what kind of mob/block/etc. should be killed/destroyed/etc. <br />
`ExtraData` Some TaskTypes have ExtraData. Example: If you want to kill mobs, ExtraData is the NameTag, the mob should have. <br />
`RewardCommand` Add this to let the Console execute a command as Reward <br>
`RewardMoney` Add this to let to add Money as Reward <br>
`FinishMessage` Add this to let the user get a message, if he finished the task