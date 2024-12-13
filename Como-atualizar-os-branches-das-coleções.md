
Crie o repositório localmente

```console
git clone https://github.com/scieloorg/Web.git
cd Web
```

Crie um apelido org para o repositório remoto do scieloorg (https://github.com/scieloorg/Web)
```console
git remote add org https://github.com/scieloorg/Web
```

Crie seu fork do https://github.com/scieloorg/Web

Crie um apelido meu para seu repositório remoto (https://github.com/seu-usuario-no-github/Web)
```console
git remote add meu https://github.com/seu-usuario-no-github/Web
```

Execute fetch org
```console
git fetch org
```

Crie um ramo local scielo_sza a partir do ramo remoto org/scielo_sza
```console
git checkout -b scielo_sza org/scielo_sza
```

Crie um ramo local scielo_sza_20241213 para realizar as mudanças
```console
git checkout -b scielo_sza_20241213
```

Execute o merge do master com o scielo_sza_20241213
```console
git merge master
```

Execute push para o seu repositório remoto, cujo apelido é 'meu'
```console
git push meu scielo_sza_20241213

```

Acesse https://github.com/scieloorg/Web e crie o PR com o ramo scielo_sza_20241213
