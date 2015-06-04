# 1.添加sshkey
# 1查看是否有ssh密钥
ls -al ~/.ssh
Lists the files in your .ssh directory, if they exist
# 2生成ssh密钥
ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
## Creates a new ssh key, using the provided email as a label
Generating public/private rsa key pair.
# 3Enter file in which to save the key (/Users/you/.ssh/id_rsa): [Press enter]
Your identification has been saved in /Users/you/.ssh/id_rsa.
 Your public key has been saved in /Users/you/.ssh/id_rsa.pub.
The key fingerprint is:
 01:0f:f4:3b:ca:85:d6:17:a1:7d:f0:68:9d:f0:a2:db your_email@example.com
# 4复制到剪贴板
clip < ~/.ssh/id_rsa.pub
 Copies the contents of the id_rsa.pub file to your clipboard
# 5添加到github-setting-sshkey  addkey
# 6test
ssh -T git@github.com
# 2. 让git记住用户名和密码
编辑工程目录下的.git/config，在最后增加
[credential]
    helper = store

