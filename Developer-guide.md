# Build
  - Install Node.js (this project is tested with v22.9.0, but it can work with versions 16....)
  - Position terminal inside repository directory
  - Execute following commands:
    - npm install *(this will install dependencies into node_modules)*
    - npm run langium:generate *(this will generate files from arlang.langium file)*
    - npm run build
    - npm run bundle *(optional - this will reduce the size of the extension and make it faster)*

# Try
  - Press F5 *(it will open new VSCode instance with included extension*)
  - You can create file with .arlang extension and start writing code

# Optional
  - if you want to try language in the web:
    - npm run bundle:serve *(this will show ip address with port, open it in the browser)*

# Package/Publish extension
Install vsce:
  -  npm install -g @vscode/vsce
Execute in project folder
  -  vsce package

File ****.vsix*** will appear in project folder. You can install it in VSCode:

![image](https://github.com/user-attachments/assets/29768f76-d3c1-406c-b234-cf2c05fd5e42)

For more information refer to [***Publishing Extensions*** official VSCode guide](https://code.visualstudio.com/api/working-with-extensions/publishing-extension).

