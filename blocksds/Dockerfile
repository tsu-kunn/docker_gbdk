FROM skylyrac/blocksds:slim-latest

ARG USERNAME=ubuntu
ARG USER_UID=1000
ARG USER_GID=$USER_UID

ENV DEBIAN_FRONTEND=noninteractive

# 必要に応じて追加ツールをインストール
RUN apt-get update \
    && apt-get install -y --no-install-recommends \
       vim \
       git \
       curl \
       unzip \
       sudo \
    && rm -rf /var/lib/apt/lists/*

# 作業ディレクトリを設定
USER $USERNAME
WORKDIR /workspace

CMD ["/bin/bash", "--login"]
