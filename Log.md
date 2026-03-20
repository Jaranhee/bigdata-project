PS C:\Users\6-112\Desktop\빅데이터분석프로그래밍\bigdata-project-b-psw> git add .
fatal: not a git repository (or any of the parent directories): .git
PS C:\Users\6-112\Desktop\빅데이터분석프로그래밍\bigdata-project-b-psw> git config user.name "psw"
fatal: not in a git directory
PS C:\Users\6-112\Desktop\빅데이터분석프로그래밍\bigdata-project-b-psw> git
usage: git [-v | --version] [-h | --help] [-C <path>] [-c <name>=<value>]
           [--exec-path[=<path>]] [--html-path] [--man-path] [--info-path]
           [-p | --paginate | -P | --no-pager] [--no-replace-objects] [--no-lazy-fetch]
           [--no-optional-locks] [--no-advice] [--bare] [--git-dir=<path>]
           [--work-tree=<path>] [--namespace=<name>] [--config-env=<name>=<envvar>]
           <command> [<args>]

These are common Git commands used in various situations:

start a working area (see also: git help tutorial)
   clone      Clone a repository into a new directory
   init       Create an empty Git repository or reinitialize an existing one

work on the current change (see also: git help everyday)
   add        Add file contents to the index
   mv         Move or rename a file, a directory, or a symlink
   restore    Restore working tree files
   rm         Remove files from the working tree and from the index

examine the history and state (see also: git help revisions)
   bisect     Use binary search to find the commit that introduced a bug
   diff       Show changes between commits, commit and working tree, etc
   grep       Print lines matching a pattern
   log        Show commit logs
   show       Show various types of objects
   status     Show the working tree status

grow, mark and tweak your common history
   backfill   Download missing objects in a partial clone
   branch     List, create, or delete branches
   commit     Record changes to the repository
   merge      Join two or more development histories together
   rebase     Reapply commits on top of another base tip
   reset      Reset current HEAD to the specified state
   switch     Switch branches
   tag        Create, list, delete or verify a tag object signed with GPG

collaborate (see also: git help workflows)
   fetch      Download objects and refs from another repository
   pull       Fetch from and integrate with another repository or a local branch
   push       Update remote refs along with associated objects

'git help -a' and 'git help -g' list available subcommands and some
concept guides. See 'git help <command>' or 'git help <concept>'
to read about a specific subcommand or concept.
See 'git help git' for an overview of the system.
PS C:\Users\6-112\Desktop\빅데이터분석프로그래밍\bigdata-project-b-psw> git add .
fatal: not a git repository (or any of the parent directories): .git
PS C:\Users\6-112\Desktop\빅데이터분석프로그래밍\bigdata-project-b-psw> git add aaaa
fatal: not a git repository (or any of the parent directories): .git
PS C:\Users\6-112\Desktop\빅데이터분석프로그래밍\bigdata-project-b-psw> https://github.com/Jaranhee/bigdata-project.git 
https://github.com/Jaranhee/bigdata-project.git : 'https://github.com/Jaranhee/bigdata-project.git' 용어가 cmdlet, 함수
, 스크립트 파일 또는 실행할 수 있는 프로그램 이름으로 인식되지 않습니다. 이름이 정확한지 확인하고 경로가 포함된 경우 경 
로가 올바른지 검증한 다음 다시 시도하십시오.
위치 줄:1 문자:1
+ https://github.com/Jaranhee/bigdata-project.git
+ ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    + CategoryInfo          : ObjectNotFound: (https://github....ata-project.git:String) [], CommandNotFoundException   
    + FullyQualifiedErrorId : CommandNotFoundException

PS C:\Users\6-112\Desktop\빅데이터분석프로그래밍\bigdata-project-b-psw> git remote add origin https://github.com/Jaranhee/bigdata-project.git
fatal: not a git repository (or any of the parent directories): .git
PS C:\Users\6-112\Desktop\빅데이터분석프로그래밍\bigdata-project-b-psw> git init
Initialized empty Git repository in C:/Users/6-112/Desktop/빅데이터분석프로그래밍/bigdata-project-b-psw/.git/
PS C:\Users\6-112\Desktop\빅데이터분석프로그래밍\bigdata-project-b-psw> git add . 
PS C:\Users\6-112\Desktop\빅데이터분석프로그래밍\bigdata-project-b-psw>  git config user.name "psw"      
PS C:\Users\6-112\Desktop\빅데이터분석프로그래밍\bigdata-project-b-psw>  git config user.email "p49720234@gmail.com" 
PS C:\Users\6-112\Desktop\빅데이터분석프로그래밍\bigdata-project-b-psw> git commit -m "프로젝트 초기 설정"
[master (root-commit) 9ed863c] 프로젝트 초기 설정
 4 files changed, 29 insertions(+)
 create mode 100644 .gitignore
 create mode 100644 aaaa.py
 create mode 100644 app.py
 create mode 100644 requirements.txt
PS C:\Users\6-112\Desktop\빅데이터분석프로그래밍\bigdata-project-b-psw> git remote add origin https://github.com/Jaranhee/bigdata-project.git
PS C:\Users\6-112\Desktop\빅데이터분석프로그래밍\bigdata-project-b-psw> git push -u origin main
error: src refspec main does not match any
error: failed to push some refs to 'https://github.com/Jaranhee/bigdata-project.git'
PS C:\Users\6-112\Desktop\빅데이터분석프로그래밍\bigdata-project-b-psw> git branch -M main 
PS C:\Users\6-112\Desktop\빅데이터분석프로그래밍\bigdata-project-b-psw> git push -u origin main 
info: please complete authentication in your browser...
Enumerating objects: 6, done.
Counting objects: 100% (6/6), done.
Delta compression using up to 16 threads
Compressing objects: 100% (4/4), done.
Writing objects: 100% (6/6), 1.53 KiB | 1.53 MiB/s, done.
Total 6 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
To https://github.com/Jaranhee/bigdata-project.git
 * [new branch]      main -> main
branch 'main' set up to track 'origin/main'.
PS C:\Users\6-112\Desktop\빅데이터분석프로그래밍\bigdata-project-b-psw> venv\Scripts\Activate.ps1 
(venv) PS C:\Users\6-112\Desktop\빅데이터분석프로그래밍\bigdata-project-b-psw> pwd

Path
----
C:\Users\6-112\Desktop\빅데이터분석프로그래밍\bigdata-project-b-psw


(venv) PS C:\Users\6-112\Desktop\빅데이터분석프로그래밍\bigdata-project-b-psw> ls


    디렉터리: C:\Users\6-112\Desktop\빅데이터분석프로그래밍\bigdata-project-b-psw


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
d-----      2026-03-20   오후 2:27                venv
-a----      2026-03-20   오후 2:46            163 .gitignore
-a----      2026-03-20   오후 2:28              6 aaaa.py
-a----      2026-03-13   오후 4:30           1035 app.py
-a----      2026-03-13   오후 2:43           1772 requirements.txt


(venv) PS C:\Users\6-112\Desktop\빅데이터분석프로그래밍\bigdata-project-b-psw> cd
(venv) PS C:\Users\6-112\Desktop\빅데이터분석프로그래밍\bigdata-project-b-psw> cd venv
(venv) PS C:\Users\6-112\Desktop\빅데이터분석프로그래밍\bigdata-project-b-psw\venv> cd ..
(venv) PS C:\Users\6-112\Desktop\빅데이터분석프로그래밍\bigdata-project-b-psw> mkdir aaa


    디렉터리: C:\Users\6-112\Desktop\빅데이터분석프로그래밍\bigdata-project-b-psw


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
d-----      2026-03-20   오후 3:09                aaa


(venv) PS C:\Users\6-112\Desktop\빅데이터분석프로그래밍\bigdata-project-b-psw> cat .gitignore
 # 媛?곹솚寃?
venv/
# Python 罹먯떆
__pycache__/
*.pyc
# ?섍꼍 蹂??
.env
# IDE ?ㅼ젙
.vscode/
.idea/
# OS ?뚯씪
.DS_Store
Thumbs.db
(venv) PS C:\Users\6-112\Desktop\빅데이터분석프로그래밍\bigdata-project-b-psw> cp aaaa
cp : 'C:\Users\6-112\Desktop\빅데이터분석프로그래밍\bigdata-project-b-psw\aaaa' 경로는 존재하지 않으므로 찾을 수 없습니
다.
위치 줄:1 문자:1
+ cp aaaa
+ ~~~~~~~
    + CategoryInfo          : ObjectNotFound: (C:\Users\6-112\...ject-b-psw\aaaa:String) [Copy-Item], ItemNotFoundExce  
   ption
    + FullyQualifiedErrorId : PathNotFound,Microsoft.PowerShell.Commands.CopyItemCommand

(venv) PS C:\Users\6-112\Desktop\빅데이터분석프로그래밍\bigdata-project-b-psw> cp aaaa.py
cp : C:\Users\6-112\Desktop\빅데이터분석프로그래밍\bigdata-project-b-psw\aaaa.py 항목을 자기 자신으로 덮어쓸 수 없습니
다.
위치 줄:1 문자:1
+ cp aaaa.py
+ ~~~~~~~~~~
    + CategoryInfo          : WriteError: (C:\Users\6-112\...t-b-psw\aaaa.py:String) [Copy-Item], IOException
    + FullyQualifiedErrorId : CopyError,Microsoft.PowerShell.Commands.CopyItemCommand

(venv) PS C:\Users\6-112\Desktop\빅데이터분석프로그래밍\bigdata-project-b-psw> cp aaaa.py
cp : C:\Users\6-112\Desktop\빅데이터분석프로그래밍\bigdata-project-b-psw\aaaa.py 항목을 자기 자신으로 덮어쓸 수 없습니
다.
위치 줄:1 문자:1
+ cp aaaa.py
+ ~~~~~~~~~~
    + CategoryInfo          : WriteError: (C:\Users\6-112\...t-b-psw\aaaa.py:String) [Copy-Item], IOException
    + FullyQualifiedErrorId : CopyError,Microsoft.PowerShell.Commands.CopyItemCommand

(venv) PS C:\Users\6-112\Desktop\빅데이터분석프로그래밍\bigdata-project-b-psw> cp aaaa.py ../aaa.py
(venv) PS C:\Users\6-112\Desktop\빅데이터분석프로그래밍\bigdata-project-b-psw> cp aaaa.py /aaa.py
(venv) PS C:\Users\6-112\Desktop\빅데이터분석프로그래밍\bigdata-project-b-psw> cp aaaa.py aaa.py
(venv) PS C:\Users\6-112\Desktop\빅데이터분석프로그래밍\bigdata-project-b-psw> mv aaa.py /aaa   
(venv) PS C:\Users\6-112\Desktop\빅데이터분석프로그래밍\bigdata-project-b-psw> file > log.txt
file : 'file' 용어가 cmdlet, 함수, 스크립트 파일 또는 실행할 수 있는 프로그램 이름으로 인식되지 않습니다. 이름이 정확한
지 확인하고 경로가 포함된 경우 경로가 올바른지 검증한 다음 다시 시도하십시오.
위치 줄:1 문자:1
+ file > log.txt
+ ~~~~
    + CategoryInfo          : ObjectNotFound: (file:String) [], CommandNotFoundException
    + FullyQualifiedErrorId : CommandNotFoundException
    + CategoryInfo          : NotSpecified: (:) [Copy-Item], DirectoryNotFoundException
    + CategoryInfo          : NotSpecified: (:) [Copy-Item], DirectoryNotFoundException
    + FullyQualifiedErrorId : System.IO.DirectoryNotFoundException,Microsoft.PowerShell.Commands.CopyItemCommand

(venv) PS C:\Users\6-112\Desktop\빅데이터분석프로그래밍\bigdata-project-b-psw> cp aaaa.py aaa/aaa.py 
(venv) PS C:\Users\6-112\Desktop\빅데이터분석프로그래밍\bigdata-project-b-psw> pip install python-dotenv
Collecting python-dotenv
  Downloading python_dotenv-1.2.2-py3-none-any.whl.metadata (27 kB)
Downloading python_dotenv-1.2.2-py3-none-any.whl (22 kB)
Installing collected packages: python-dotenv
Successfully installed python-dotenv-1.2.2

[notice] A new release of pip is available: 25.0.1 -> 26.0.1
[notice] To update, run: python.exe -m pip install --upgrade pip
(venv) PS C:\Users\6-112\Desktop\빅데이터분석프로그래밍\bigdata-project-b-psw>