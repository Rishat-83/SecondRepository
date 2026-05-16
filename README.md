# SecondRepository

## Директивы для отправки коммита на удаленный репозиторий

    echo "# SecondRepository" >> README.md
    git init
    git status
    git add .
    git commit -m "commit"
    git branch -M master
    git remote add origin https://github.com/Rishat-83/SecondRepository.git
    git push -u origin master

## Для последующих коммитов

    git add .
    git commit -m'комментарий'
    git push
