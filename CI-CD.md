# 自動テスト
[.github/workflow/test.yml](https://github.com/nacomer/nacomer_express/blob/main/.github/workflows/test.yml)に記載の定義によって自動テストを回しています

## Workflow実行条件
```
on:
  push:
  pull_request:
    branches: [main]
```
- pushが行われた時(ブランチ指定なし)
- mainブランチに対してpull requestが出された時
に実行する

## ジョブ定義
```
jobs:
  test:
```
GitHub Actionsでは一つのWorkflowの中に複数のジョブを定義することが出来ますが、ここではtestというジョブのみを宣言しています。

## 動作環境(サービスコンテナ)
```
    runs-on: ubuntu-latest
    container: node:14.15.1-alpine3.12

    services:
      postgres:
        image: postgres
        env:
          POSTGRES_PASSWORD: password
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
          --name postgres
```
ジョブの実行環境としてubuntuのマシンを用意しています。
その上でジョブ実行用のnodeのコンテナとpostgresの[サービスコンテナ](https://docs.github.com/ja/free-pro-team@latest/actions/guides/about-service-containers)を定義しています。  
後続のジョブステップのジョブは基本的に`container`で指定したnodeのコンテナ上で実行されます。  

## 環境変数
```
    env:
      DB_HOST: postgres
      DB_NAME: nacomer
      DB_USER: postgres
      DB_PASSWORD: password
      JWT_KEY: ${{ secrets.JWT_KEY }}
```
ここではジョブ内で共通で使用する環境変数を定義しています。
ここで定義した環境変数は各ジョブステップの全てで使用できます。
また、別途各ジョブステップ内で環境変数を定義することも可能です。
`JWT_KEY: ${{ secrets.JWT_KEY }}`はリポジトリ設定のSecretsに指定した情報を呼び出しています。

## ジョブステップ
```
    steps:
    - name: Checkout code
      uses: actions/checkout@v2

    - name: Install dependencies
      run: yarn --frozen-lockfile

    - name: Create Database
      run: yarn create-db

    - name: Setup Database
      run: yarn setup

    - name: Run test
      run: yarn test-only

    - name: Lint code
      run: yarn lint
```
実際に実行するコマンドはジョブステップとして記述します。  
記述する方法は`run`で実際にコマンドを指定する方法と`uses`で既に定義されたアクションを使用する方法の２つがあります。  
自分で定義した[プライベートアクション](https://docs.github.com/ja/free-pro-team@latest/actions/creating-actions)を使用することも可能です。

# 自動デプロイ
[.github/workflow/deploy.yml](https://github.com/nacomer/nacomer_express/blob/main/.github/workflows/deploy.yml)に記載の定義によって自動デプロイを実施しています

## Workflow実行条件
```
on:
  push:
    branches: [main]
```
mainブランチに変更がpushされた場合にのみ実行されます

## ジョブ定義
```
jobs:
  deploy:
```
GitHub Actionsでは一つのWorkflowの中に複数のジョブを定義することが出来ますが、ここではdeployというジョブのみを宣言しています。  
GitHub Actionsのyamlファイルでは一つのファイルに実行条件を一種類しか設定することができないため自動テストとファイルを分けています。  
厳密に言うとjobの中で条件を見て分岐することも可能ですが、わざわざやる必要もないので分離しています。

## 動作環境
```
    runs-on: ubuntu-latest
```
ここで行うのはdockerイメージのビルドとAWS上でのデプロイ指示のため実行環境は特に詳細に指定していません。  
ジョブ実行環境の選択肢に関しては[こちら](https://docs.github.com/ja/free-pro-team@latest/actions/reference/workflow-syntax-for-github-actions#jobsjob_idruns-on)を参照。

## ジョブステップ
各ジョブステップについて説明します。

- リリース対象のコードにチェックアウト
```
    steps:
    - name: Checkout code
      uses: actions/checkout@v2
```
- ECRのレジストリ情報取得とプッシュのための事前ログイン
```
    - name: Configure AWS Credentials # AWSアクセス権限設定
      uses: aws-actions/configure-aws-credentials@v1
      with:
        aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
        aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
        aws-region: ap-northeast-1

    - name: Login to Amazon ECR # ECRログイン処理
      id: login-ecr
      uses: aws-actions/amazon-ecr-login@v1
```

- dockerイメージをビルドしてECRへpush  
`${{ steps.login-ecr.outputs.registry }}`で前のステップ(`id: login-ecr`)で取得したregistry情報を取得しています。  
`${{ secrets.AWS_ECR_REPO_NAME }}`ではレポジトリに保存されたECRのレポジトリ名を、`${{ github.sha }}`ではこのWorkflowのトリガとなったコミットのSHAを取得しています。
```
    - name: Build, tag, and push image to Amazon ECR # ECRイメージPush
      env:
        ECR_REGISTRY: ${{ steps.login-ecr.outputs.registry }}
        ECR_REPOSITORY: ${{ secrets.AWS_ECR_REPO_NAME }}
        TAG: ${{ github.sha }}
      run: |
        IMAGE_TAG=${TAG}
        docker build -t $ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG .
        docker push $ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG
```
- ECSタスク定義ファイルを作成(後述)
```
    - name: Render Amazon ECS task definition # ECSタスク定義ファイルレンダリング
      id: render-container
      uses: aws-actions/amazon-ecs-render-task-definition@v1
      with:
        task-definition: aws/task-definition.json # レポジトリ以下のタスク定義ファイルがあるPath
        container-name: nacomer-api-service
        image: ${{ steps.login-ecr.outputs.registry }}/${{ secrets.AWS_ECR_REPO_NAME }}:${{ github.sha }}
```
- 前のステップで作ったECSタスク定義ファイルをもとにサービスのデプロイ指示
```
    - name: Deploy to Amazon ECS service # ECSサービスデプロイ
      uses: aws-actions/amazon-ecs-deploy-task-definition@v1
      with:
        task-definition: ${{ steps.render-container.outputs.task-definition }}
        service: nacomer-api-service
        cluster: nacomer-api-cluster
```
- dockerイメージの保存(おまけ)
```
    - name: Save docker image
      env:
        ECR_REGISTRY: ${{ steps.login-ecr.outputs.registry }}
        ECR_REPOSITORY: ${{ secrets.AWS_ECR_REPO_NAME }}
        TAG: ${{ github.sha }}
      run: |
        IMAGE_TAG=${TAG}
        docker save $ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG > nacomer_api.tar
```
- artifactとしてdockerイメージをダウンロードできるようにアップロード
```
    - name: Upload docker image
      uses: actions/upload-artifact@v2
      with:
        name: nacomer_api_image
        path: nacomer_api.tar
```

## ECSのタスク定義レンダリングについて
[aws/task-definition.json](https://github.com/nacomer/nacomer_express/blob/main/aws/task-definition.json)で定義した雛形をもとにECSのタスク定義を作成・更新しています。（次のステップでデプロイ）  
ECSのタスク定義は一度ECSのコンソール上で作成したものをコピーし、下記のフィールドを削除したものになります。(deploy時に上書きされる項目のため)  
(詳細は[Qiita記事](https://qiita.com/momotaro98/items/a0791969172ac94cfe47)参照)
- compatibilities
- taskDefinitionArn
- requiresAttributes
- revision
- status  
このレンダリングジョブステップでは、雛形をもとに雛形で指定されているコンテナイメージを前段でプッシュしたコンテナイメージに上書きしています。