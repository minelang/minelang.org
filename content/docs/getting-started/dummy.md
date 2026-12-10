---
title: Dummy
description: desc..
icon: terminal
weight: 12
---

desc..

---

- ### A dummy Program

    ```mine
    # file : dummy.m
    # desc : Example


    ╔════════════════════════════════════════ BODY ════════════════════════════════════════╗

        fn main() void {
            @print("Dummy!\n");
        }

    ╚══════════════════════════════════════════════════════════════════════════════════════╝
    ```

    ```bash
    mine run dummy.m
    ```

    ```text
    Dummy!
    ```

---

- ### Create a Dummy Project

    ```bash
    mine init hello     # creates hello/ project (folder)
    cd hello            # move to it
    ```

    > now you have:

    ```
    hello/
    ┣ config.json
    ┗ src/
      ┗ dummy.m  # same
    ```

    >  `config.json`:
   
    ```json
    {
        "name": "hello",
        "type": "exe",
        "main": "src/main.m"
    }
    ```

    > Run

    ```bash
    mine run
    ```

    ```text
    Dummy!
    ```

---

- ### Create a Dummy Test

    > You can use the `test` stmt directly in your files :

    ```mine
    ╔════════════════════════════════════════ TEST ════════════════════════════════════════╗

        fn dummy() bool { return true; }

        test dummy { // can be "dummy"
            const testing = @import("std").testing;

            try testing.expect(dummy());
        }

    ╚══════════════════════════════════════════════════════════════════════════════════════╝
    ```

    > Run the test:

    ```bash
    mine test # also works with <path>
    ```

    ```text
    ✔  Test "dummy" passed
    ```
    
---

- ### Build a Dummy Program

    ```bash
    mine build
    ```

    ```text
    ✔  Built build/main.exe
    ```

    > Now you have:

    ```
    hello/
    ┣ ...
    ┗ build/
      ┗ ...
      ┗ main.exe
    ```

    > Run your program:

    ```bash
    ./build/main.exe
    ```

    ```text
    Dummy!
    ```

    ---

- ### As a Package

    > Edit `config.json`

    ```json
    {
        "name": "hello",
        "type": "pkg",
        "version": "0.0.1",
        "main": "src/main.m"
    }
    ```

    > Usage:
    
    ```bash
    mine link # ...
    mine unlink # ...
    mine add # ...
    mine remove # ...
    mine publish # ...
    ```

---
