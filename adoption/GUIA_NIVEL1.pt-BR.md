# Nível 1 em um estaleiro sem software

Guia de duas páginas para o Nível 1 de conformidade (Medido) do Protocolo MRV-P. Não acrescenta
nada à especificação: onde este guia e a [SPEC.pt-BR.md](../SPEC.pt-BR.md) divergirem, vale a
especificação.

O Nível 1 pede três coisas: pesar cada carga em balança certificada (cláusula 2), registrar que
tipo de evidência sustenta cada peso (cláusula 3) e publicar a distância entre a estimativa e o
resultado pesado (cláusula 8).

## O que é preciso ter

- Acesso a uma balança rodoviária com certificação metrológica válida. Não precisa ser sua: a
  portaria de um terminal, a balança do comprador ou uma balança pública servem, desde que o
  certificado esteja válido no dia e uma cópia dele seja guardada.
- Uma linha por carga em [load_record_template.csv](load_record_template.csv), ou as mesmas
  colunas em qualquer planilha.
- Uma pasta, física ou digital, onde todo tíquete fica guardado.

## Antes do primeiro corte

1. Dê um identificador à campanha. Um ativo é uma campanha.
2. Anote a massa que espera recuperar e de onde vem o número. Se um engenheiro fez o levantamento
   peça a peça, registre como **levantamento estrutural**. Se o número é de registro ou do
   fabricante (deslocamento leve, massa de catálogo), registre como **valor declarado**. Os dois
   não são intercambiáveis (cláusula 8.1).
3. Defina como as cargas serão agrupadas em lotes. Toda carga pertence a exatamente um lote, e todo
   lote a exatamente uma campanha.

## A cada carga

1. Pese o veículo na entrada e na saída, na balança certificada. Uma pesagem por movimento de
   veículo.
2. Preencha uma linha: data, lote, material, massa bruta, tara e líquida, balança, número do
   tíquete, destinatário e destino, e os números do MTR e da nota fiscal.
3. Arquive o tíquete. Uma foto tirada na portaria é um bom reforço, não um substituto.
4. Registre a camada de evidência da linha:
   - `E1` — o tíquete certificado original está guardado.
   - `E2` — o original se perdeu e a linha foi reconstituída a partir de fonte primária, como o
     relatório de pesagem do comprador ou uma nota fiscal que declara o peso.
   - `E3` — a massa é uma estimativa, sem documento por trás.

**Nunca** preencha uma linha dividindo um total entre viagens. Massa obtida assim não é medição
nos termos do requisito 2.1, por mais linhas que produza.

## No encerramento da campanha

1. Some a massa líquida por material e por camada de evidência.
2. Calcule a razão em relação ao que era esperado e dê a ela o nome certo:
   - `k = massa pesada / levantamento estrutural`, quando existe levantamento de engenharia;
   - `r = massa recuperada / valor declarado`, quando só existe valor de registro ou de fabricante.
   Nunca publique um com o nome do outro (requisito 8.2).
3. Compare o seu total com o peso oficial ou o do comprador. Anote a causa de qualquer diferença,
   ou declare que ela não tem explicação (o requisito 7.2 vale a partir do Nível 2 e é boa prática
   no Nível 1).
4. Preencha [o checklist](../conformance/CHECKLIST.md) e publique a sua declaração, com todas as
   respostas `N`. Uma corrente que não foi pesada por carga é declarada como tal; ela não invalida
   as correntes que foram (cláusula 11.1).

## Confira o seu registro

Descreva a campanha no formato de [campaign_template.json](campaign_template.json) e rode o
verificador de referência, que só precisa de Python 3, sem instalação:

```bash
python3 tools/check.py caminho/da/sua_campanha.json
```

## O que o Nível 1 não dá

O Nível 1 diz que a massa foi medida e que evidência a sustenta. Ele não pontua lotes, não libera
nenhuma alegação e não estabelece fator de carbono. Isso é dos Níveis 2 e 3. Um estaleiro no
Nível 1 deve dizer "medido por carga, com camada de evidência registrada", e nada além.

## Conte o que quebrou

O mais útil que um segundo estaleiro pode enviar é o relato de onde este guia não resistiu a uma
obra real. Veja [CONTRIBUTING.md](../CONTRIBUTING.md).
