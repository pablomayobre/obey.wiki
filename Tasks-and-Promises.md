Obey comes with a Tasks + Promises system, that allows you to chain operations. This becomes pretty useful when creating complex orders.

## Operation
Let's call the Task or Promise an _Operation_, this operations have two methods which allow you to control when an operation is executed.

### `operation:next(op)`

### `operation:execute(args...)`

## Task

### `obey.tasks.newTask(name, solve, cleanup)`

## Promise

### `obey.tasks.newPromise(name, solve)`

### `obey.tasks.newPromise(name, solution...)`
