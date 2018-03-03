Compiling OTHire on Debian 7

Comece obtendo suas dependências:

`sudo apt-get -y install autoconf build-essential pkg-config libboost-dev libgmp3-dev libxml2-dev liblua5.1-0-dev libmysqlclient-dev libcrypto++-dev ccache libboost-filesystem-dev libboost-regex-dev libboost-system-dev libboost-thread-dev libssl-dev lua5.1 liblua5.1-sql-mysql-dev libncurses5-dev git`

Então, vamos clonar esse repositório:

git clone https://github.com/Qwizer/rlmap740x

Agora vá para a localização das source:

`cd source`

Permite gerar arquivos de compilação:

`sh autogen.sh`

Permite configurar a nossa compilação:

./configure --enable-mysql --enable-server-diag

gora vamos compilar:

make -j 2

Você pode adicionar -j x para ``make`` e substituir X pelo número de núcleos + 1 que você possui. Isso acelerará a compilação.