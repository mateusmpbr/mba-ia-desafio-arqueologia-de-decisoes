# ADR-012: Anexos no Amazon S3 com download por URL pré-assinada

- **Status:** Accepted
- **Data:** 2021-08-10
- **Fonte da data:** discussão do #arquitetura de 2021-08-10 (`contexto/slack/arquitetura.md`) e commit `72295a3` do mesmo dia
- **Decisores:** Rafael Lima, Thiago Fonseca, Juliana Prado
- **Relações:**
  - depends on [ADR-011](ADR-011-migracao-da-infraestrutura-para-aws.md)
  - relates to [ADR-013](ADR-013-sessoes-no-redis.md)

## Contexto e problema

Desde 2019, exames e documentos anexados pela recepção ficavam no disco local do servidor, no disco `anexos` do Laravel, e o download passava pelo Laravel, que conferia o login (`33e9bfb`, `docs/ARQUITETURA.md`, "Anexos"). Em 2021-08-09, já na AWS ([ADR-011](ADR-011-migracao-da-infraestrutura-para-aws.md)), subiu a segunda instância da aplicação atrás do balanceador. No dia seguinte a Clínica Movimento relatou que "o anexo sumiu": "upload caiu numa instância e o download na outra" (Juliana). A segunda instância foi retirada até a solução.

## Fatores de decisão

- Permitir várias instâncias da aplicação sem estado local de arquivos.
- O arquivo nunca pode ficar público, porque são dados de saúde.
- Acesso mínimo da aplicação ao armazenamento.

## Opções consideradas

1. **Manter os anexos no disco local com uma única instância**, o paliativo adotado no próprio dia ("tira a segunda instância por enquanto").
2. **Amazon S3, com download por URL pré-assinada.**
3. **Needs Input:** as fontes não citam outra alternativa (disco compartilhado entre instâncias, afinidade de sessão no balanceador ou download sempre via aplicação).

## Decisão

Opção escolhida: **2, S3 com URL pré-assinada**. Rafael: "anexos vão pro S3. download por URL pré-assinada (`temporaryUrl`), expirando em poucos minutos. o arquivo nunca fica público". O Thiago criou o bucket com bloqueio de acesso público e criptografia, e uma role da aplicação só com put/get. O disco S3 entrou em `72295a3`, o upload e o download em `1eec607`, e a cópia dos cerca de 41 mil arquivos existentes foi feita pelo comando `anexos:migrar-para-s3` (`220dd2e`). Os arquivos locais foram apagados em 2021-08-19, depois de conferidas as contagens.

### Prós e contras das opções

**Disco local com uma instância**
- Prós: nenhuma mudança.
- Contras: impede a segunda instância, porque o upload e o download caem em servidores diferentes.

**S3 com URL pré-assinada**
- Prós: armazenamento compartilhado por todas as instâncias; o arquivo não é público; a URL expira; a aplicação não transfere o arquivo no download.
- Contras: dependência de um serviço externo; quem tem a URL acessa o arquivo durante a validade dela (consequência do mecanismo, não discutida nas fontes).

## Consequências

### Positivas
- A aplicação voltou a ter duas instâncias em 2021-08-18, com "upload e download alternando instância, tudo ok" (Marcos).
- No HEAD: `app/Anexos/ArmazenamentoAnexos.php` grava no disco `s3`, com um prefixo por clínica e por agendamento e nome do arquivo em UUID, e gera URL temporária válida por 10 minutos; `app/Http/Controllers/AnexoController.php` redireciona para ela.

### Negativas
- O download deixou de passar pela aplicação: ela confere o login e a clínica ao gerar a URL, mas não no acesso ao arquivo.
- Em desenvolvimento é preciso um S3 local: MinIO de 2021 até 2025 (`72295a3`), depois o S3Mock da Adobe, com o bucket criado na subida (`23ac85a`). Foi preciso também um endpoint público separado para as URLs (`AWS_PUBLIC_ENDPOINT`, `config/filesystems.php`).
- O Content-Type precisou ser gravado explicitamente no upload (`6ac7756`).

## Evidências

- **Commits:** `72295a3` (disco S3 e serviço S3 local no compose), `1eec607` (anexos no S3 com URL temporária), `220dd2e` (comando para migrar anexos locais para o S3), `6ac7756` (Content-Type dos anexos), `d7a7363` (remove o comando de migração já executado).
- **Arquivos:** `app/Anexos/ArmazenamentoAnexos.php`, `app/Http/Controllers/AnexoController.php`, `config/filesystems.php`, `app/Console/Commands/MigrarAnexosParaS3.php`.
- **Rastros:** `contexto/slack/arquitetura.md` (2021-08-10 a 2021-08-19); `docs/ARQUITETURA.md` ("Anexos", o modelo anterior).
