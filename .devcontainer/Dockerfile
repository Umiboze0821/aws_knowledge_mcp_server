# ベースイメージ（Microsoft公式 devcontainer）
FROM mcr.microsoft.com/devcontainers/python:3.13

# rootユーザーでツールをインストール
USER root

# 必要パッケージ
RUN apt-get update \
    && apt-get install -y \
    curl \
    unzip \
    groff \
    less \
    && rm -rf /var/lib/apt/lists/*

# AWS CLI v2 インストール
RUN curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip" \
    && unzip awscliv2.zip \
    && ./aws/install \
    && rm -rf aws awscliv2.zip

# AWS SAM CLI インストール
RUN curl -Lo sam-installation.zip https://github.com/aws/aws-sam-cli/releases/latest/download/aws-sam-cli-linux-x86_64.zip \
    && unzip sam-installation.zip -d sam-installation \
    && ./sam-installation/install \
    && rm -rf sam-installation sam-installation.zip

# Python パッケージ更新
RUN pip install --upgrade pip

# vscodeユーザーへ戻す
USER vscode