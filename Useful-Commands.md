## Find And Replace
Let's say we have a bunch of typescript files under folder `pageobjects` and in all the files we need to find a text and replace
```js
//Current Value
import {....} from '../../base/google/mydriver/input'

//To be updated
import {....} from '@google/base/mydriver/input'
```
* Basically we want to replace `../../base/google` with `@google/base` 
* In the terminal go to the pageobjects directory using `cd pageobjects`
* Then execute the below command 
```console
find . -name '*.ts' -type f -exec sed -i 's|../../base/google|@google/base|g' {} +
```
* This command finds all `.ts` files in the current directory and its subdirectories
* And replaces all instances of `../../base/google` with @google/base in those files.
* Note that the `-i` flag with `sed` edits the files in place, so back up your files before running the command
* The + at the end of the command is used to group the sed commands together and improve performance.

* In mac the sed command will not work, so we can try the below
```console
find . -name '*.ts' -exec sed -i '' 's#../../base/google#@google/base#g' {} \;
```
* If we want to navigate to the folder in the command itself then instead of `find .` use `find src/tests/pageobjects`
