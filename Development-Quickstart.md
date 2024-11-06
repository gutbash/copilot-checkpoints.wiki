This page shows how to start developing the copilot-checkpoints plugin based on Twinny.

### Prerequisites
- [Visual Studio Code](https://code.visualstudio.com/)
- [Git](https://git-scm.com/)

### Steps
These steps are done on Windows 11. Let the team know if you need help doing this on a different operating system.

1. Go to the [repository](https://github.com/gutbash/copilot-checkpoints), click on the green `Code` button, then hit the copy icon.

![image](https://github.com/user-attachments/assets/fef8df6f-7874-47ac-966b-e1f01ddb28a6)

2. Choose a place to store this project, then navigate into it.

![image](https://github.com/user-attachments/assets/e3dcb7e3-1b2d-488e-9699-8e54743a453b)

3. Right-click on a space in the projects folder, hit `Show more options`, then `Git Bash Here`. In the window that appears, paste `git clone https://github.com/gutbash/copilot-checkpoints`. This will clone the repository to your projects folder.

![image](https://github.com/user-attachments/assets/99f4204d-20c8-4a04-89bf-6f07ea7dc11a)

4. Navigate into the `copilot-checkpoints` folder. Right-click on a space in the projects folder, hit `Show more options`, then `Open with Code`. This will open the project in VSCode.

![image](https://github.com/user-attachments/assets/e4790852-f34b-402a-ab1c-d2c9c9edfdaf)

5. Click `Terminal` in the top left, then `New Terminal`. You can also press **Ctrl+Shift+`**

![image](https://github.com/user-attachments/assets/f084d3cd-3265-4120-a331-4cc9c6368a4b)

6. Run `npm install`. This will install the necessary packages to run the plugin.

![image](https://github.com/user-attachments/assets/7ee018ad-7766-49d8-bc0a-2e9e86cf757e)

7. Press `F5` to start the development server (the `F5` key is usually located on the top row of the keyboard), then hit `Debug Anyway` from the window that pops up. This will open a new VSCode window.

![image](https://github.com/user-attachments/assets/1962c65d-a667-4cd9-8015-a19ab5e38cde)

8. The original window is your (1) development environment where you can develop the plugin. The new window that opens is your (2) test environment where you can test the plugin.

![image](https://github.com/user-attachments/assets/202496f8-0ae7-4553-bea5-497454e602c0)

9. Press **Ctrl+Shift+P** in your (1) development environment, then search for `Developer: Toggle Developer Tools`. This will open a new window.

![image](https://github.com/user-attachments/assets/ba607283-a837-4da4-bf8d-efa07d75a9db)

10. This new window allows you to see development messages that occur in the (2) test environment.

![image](https://github.com/user-attachments/assets/aa006a77-259f-4e66-80e6-ae2312a1ab91)

Congratulations! You can start developing the plugin.