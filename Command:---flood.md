# Command: //flood
## Usage
`//flood`
## Permission
`we.command.flood`
## Description
Opens the "flood" tool's menu

Upon interacting with a block, it will try to fill the area around the block's side with the specified blocks.

### Example

You dug a hole for a lake into the ground and want to fill it with water.

You configure the tool in the menu to use water, and interact with the floor. The tool fills out the area with water.

## Troubleshooting
If the flood menu does not open, here are 2 possible issues that should explain what went wrong.

* Call to undefined method pocketmine\Player::sendForm()

You use an unsupported software, or an incorrect branch. You **MUST** use [pmmp/forms-api](https://github.com/pmmp/PocketMine-MP/tree/forms-api)

* No error

You might not have the permission to use the command, or your server software is not up-to-date.