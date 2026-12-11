# Undo and Redo for an Integer Array

A C++ command-line editor that demonstrates undo and redo with two history stacks. It reads integers from a file, lets you insert or delete by position, and saves the resulting array.

![Verified run showing an insertion, undo, redo, and saved result](docs/images/demo.png)

[Course report (Vietnamese PDF)](BaoCao.pdf) · [Sample input](sources/input.txt) · [License](LICENSE)

## Tech Stack

<p align="center">
  <img alt="C++" src="https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&amp;logo=cplusplus&amp;logoColor=white">
</p>

## Run the demo

From the repository root, with a C++17 compiler:

~~~sh
c++ -std=c++17 sources/main.cpp sources/function.cpp -o /tmp/undo-redo
demo_dir=$(mktemp -d)
cd "$demo_dir"
printf '2 4 6
' > input.txt
/tmp/undo-redo
~~~

Enter `2`, then position `2` and value `9`, on separate lines. Enter `3` to undo, `4` to redo, `5` to save to `output.txt`, or `7` to quit. Positions in the menu start at 1. Option `6` reloads the original input and clears both histories.

## How the history works

~~~mermaid
flowchart LR
    A["Insert or delete an integer"] --> U["Store edit in undo stack"]
    U --> R["Undo: reverse edit and move it to redo"]
    R --> D["Redo: replay edit and move it back to undo"]
~~~

Each record stores the action, position, and value needed to replay or reverse the edit. The history stacks are backed by dynamically resized arrays in this version. The demo covers inserting `9`, undoing it, redoing it, and verifying the saved output.

[Menu and edit dispatch](sources/main.cpp) · [Array and history operations](sources/function.h)
