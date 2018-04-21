O sistema possui fácil configuração através da pasta Configuration, basicamente para um primeiro acesso você terá que ter acesso a um banco de dados e um servidor PHP com versão igual ou superior a 5.6. Altere os dados da pasta configuration/conexao.json com os dados correspondentes aos do seu banco de dados, importe o seguinte código SQL para seu banco:

```sql
SET NAMES utf8;
SET time_zone = '+00:00';
SET foreign_key_checks = 0;
SET sql_mode = 'NO_AUTO_VALUE_ON_ZERO';

DROP TABLE IF EXISTS `trabalhos`;
CREATE TABLE `trabalhos` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `autor` varchar(45) DEFAULT NULL,
  `autorid` varchar(45) DEFAULT NULL,
  `enviadoem` varchar(45) DEFAULT NULL,
  `titulo` varchar(45) DEFAULT NULL,
  `descricao` varchar(120) DEFAULT NULL,
  `avaliado` int(11) DEFAULT NULL,
  `nota` int(11) DEFAULT NULL,
  `comentarios` text,
  `area` varchar(45) DEFAULT NULL,
  `avaliador` varchar(45) DEFAULT NULL,
  `avaliadorid` varchar(45) DEFAULT NULL,
  `avaliadoem` varchar(45) DEFAULT NULL,
  `arquivo` text,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;


DROP TABLE IF EXISTS `usuarios`;
CREATE TABLE `usuarios` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `email` varchar(255) DEFAULT NULL,
  `senha` varchar(255) DEFAULT NULL,
  `nome` varchar(255) DEFAULT NULL,
  `sobrenome` varchar(255) DEFAULT NULL,
  `telefone` varchar(45) DEFAULT NULL,
  `lattes` varchar(255) DEFAULT NULL,
  `rg` varchar(45) DEFAULT NULL,
  `cpf` varchar(45) DEFAULT NULL,
  `nascimento` varchar(45) DEFAULT NULL,
  `rua` varchar(45) DEFAULT NULL,
  `bairro` varchar(45) DEFAULT NULL,
  `estado` varchar(45) DEFAULT NULL,
  `cep` varchar(45) DEFAULT NULL,
  `img` varchar(45) DEFAULT NULL,
  `tipo` varchar(45) DEFAULT NULL,
  `ativo` varchar(45) DEFAULT NULL,
  `complemento` varchar(45) DEFAULT NULL,
  `perfil` varchar(45) DEFAULT NULL,
  `trabalhos` int(11) DEFAULT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
```

Em seguida altere o valor do public (que está em configuration/saoe.json) para o URL público de seu site e em seguida acesse a página inicial. Se estiver tudo certo crie uma conta como organizador e mude a coluna 'ativo' para 1. Em seguida é só desfrutar do que estiver disponível para uso.

## Instalador
Futuramente todo esse procedimento será automatizado com um instalador, então basta aguardar. 