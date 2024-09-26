# What is Arlang
Arlang is a DSL (Domain Specific Language) for modeling AUTOSAR (classic). It allows you to edit and create ARXML files using Arlang syntax. The main goal of it is to create one language that other vendors can use to create their validator and IDE tools (e.g., Eclipse Theia). The ultimate goal is for engineers to have one standard for modeling.

# Why this project exists
ARXML is hard to work with. Companies opted to create proprietary tools to work with it. However, it has created significant problems. The tools they used are outdated, buggy, and not open-sourced. Not being open-source means that for any kind of problem you either get help from local colleagues or you are stuck wondering and reading an endless amount of PDFs just to figure out what you need to click. Tools are based on GUIs which hide a lot of behind the scene work which makes it hard to reuse what is already being done (once you do something with GUI you do not have a transparency of what changed, so if you want to reuse it you don't know where to look). It is also hard to learn those tools because you wonder if it is how the tool work or how AUTOSAR works, but by focusing on the tool itself you lose track on the actual development concepts. Different companies provide different tools and if you are familiar with one tool you will have problems working with other tools.

AUTOSAR slogan - Cooperate on standards, compete on implementation. Modeling gives headaches instead of solving them, the goal of this language and tool is to eliminate those problems.

# How can vendors extend this language
Language should always be the same, vendors should provide their validation and additional tools. As Eclipse Theia is free to use distribution friendly and based on VSCode, user experience is so much better than outdated traditional Eclipse-based IDEs.

# Why language instead of GUI
- Engineers are used to working with modern programming environments such as VSCode
- Writing something with a language is easier to reuse as you have transparency of what is done and can copy and paste code easily

# AUTOSAR parts that I want to model are not supported in Arlang
This is an open-source, so anyone is free to extend the language. If something is not able to be modeled, it won't be deleted from ARXML. Arlang allows user to create new ARXML and modify existing ones. No element from ARXML that is not supported is deleted or modified. E.g., if you attempt to copy interface from one package to another, it will be copied with all contents of that interface whether or not those contents are supported for transformation or not. This allows for the usage of Arlang with existing tools (in theory).