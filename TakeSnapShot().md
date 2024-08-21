# TakeSnapShot()

`TakeSnapShot(slice []int, snapshotname string, customId string, snapshotvar *[][]interface{}) []int`

^This saves the current slice into a 2d interface. provide the current state of the slice in the first arg, snapshotname will be used to identify the snapshot when trying to access it, customId is for debugging, and snapshotvar is the 2d interface to save into^