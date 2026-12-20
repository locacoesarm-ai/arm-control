# Recuperação e validação

## Materiais para preservar em armazenamento privado

1. **AppSheet** — preserve a versão em uso e, se disponível, uma cópia independente do aplicativo. Registre a versão e gere a documentação do editor. Complete lacunas com capturas das fontes, tabelas, colunas físicas e virtuais, chaves, referências, expressões, slices, telas, ações, bots, autenticação e filtros de segurança.
2. **Google Sheets** — preserve uma cópia nativa de ARM_CONTROL_V1 com todas as abas, inclusive ocultas, fórmulas, intervalos nomeados, validações, proteções, localidade e fuso. Uma exportação XLSX auxilia a análise, mas pode perder recursos do Google Sheets.
3. **Arquivos vinculados** — preserve a estrutura de pastas, caminhos relativos e correspondência entre registros e fotos. Inclua modelos de documentos e comprovantes de aceite quando existirem.
4. **Dependências** — se houver, preserve projetos Apps Script, manifestos, gatilhos, integrações e fontes adicionais. Registre quais conexões exigem nova autorização. Mantenha credenciais no gerenciador de segredos da organização.

Anote a data e a versão de cada cópia. Mantenha o backup integral sob controle da ARM. Para análise, compartilhe apenas cópias sanitizadas por canal restrito. Substitua identificadores de forma consistente entre as tabelas e use imagens fictícias. Revise também comentários, metadados e valores embutidos em fórmulas.

## Ensaio de recuperação

- Confira todas as conexões da cópia antes da primeira sincronização. Aponte fontes e pastas para cópias isoladas. Desative envios, gatilhos e integrações externas na cópia antes de testar.
- Compare abas, cabeçalhos, tipos, chaves e referências. Verifique se cada anexo de teste abre a partir do registro correto.
- Com dados fictícios, acompanhe uma ordem de serviço com equipamento, operador, leituras e fotos. Confira as três categorias de horas com exemplos aprovados pela ARM, incluindo uma exclusão.
- Verifique o aceite, o fechamento, os valores financeiros e os eventos correspondentes segundo as regras recuperadas. Teste o acesso com perfis distintos.
- Registre resultado esperado, observado e divergências por versão. Só considere a recuperação completa após validar os vínculos, as regras e as permissões com a ARM.

Este roteiro ainda não foi executado. A documentação do editor e o XLSX, isoladamente, não garantem recuperação integral.
