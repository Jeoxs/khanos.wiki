[<h1 align="center">Frequently Asked Questions</h1><p align="center"><img src="https://user-images.githubusercontent.com/1626493/125200977-3a0fe480-e23b-11eb-8112-f3ccbe1f9bb4.png"
      alt="Get it now on the Releases Page"
      height="200"></p>](https://github.com/Jeoxs/khanos/releases)

## Where can I download the App?
The app itself can be downloaded from the Release sections of this repository [here](https://github.com/Jeoxs/khanos/releases)!

## What is "Kanboard's Endpoint"?
This application is a client for Kanboard Instances. Kanboard is a Free Open Source Project Management System. You can visit [Kanboard's Official Website](https://kanboard.org/) or the [Official Repository](https://github.com/kanboard/kanboard) for instructions about how to get it and install it.

## Does this app works on its own?
No! This app needs to point to a Kanboard instance on the internet (or network).

## When I drag a task to a new position in Kanban, the changes are not refreshed completely in Kanboard. What to do?
This is (probably) happening because your Kanboard instance needs an update to the SubtaskProcedure API file. I recently sent a Pull Request (which was approved) for adding the position parameter in this specific procedure. You can see the changes [here](https://github.com/kanboard/kanboard/commit/add701d8d706794097d5ca6cd7d314c4ea29ef4b)

### Instructions to Fix
- Update your kanboards instance files to the last version from the [Official Kanboard Repository](https://github.com/kanboard/kanboard) (Master Branch)..
Or
- Download the app/Api/Procedure/SubtaskProcedure.php from Master which has [this modification](https://github.com/kanboard/kanboard/commit/add701d8d706794097d5ca6cd7d314c4ea29ef4b).

After upgrading the file, You should expect the normal behavior of tasks in kanban.

## Where can I report bugs and errors?
You can visit [Khanos Issues Page](https://github.com/Jeoxs/khanos/issues) and submit a new issue with your report or inquiry

