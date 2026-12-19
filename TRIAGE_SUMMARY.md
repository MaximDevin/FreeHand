# Итоги обработки microsoft/FreeHand (issues и pull requests)

Обработано PR: 320 — включено 208, отложено 107, отклонено 3, дубликаты 2, частично 0.

Ветка: `integrate/batch1` в форке https://github.com/MaximDevin/FreeHand (запушена).

## Отклонённые и дубликаты

- PR #304 (REJECTED): widens anthropic SDK to <3; the <2 pin is deliberate (2.x changes API-key auth)
- PR #651 (REJECTED): older materialize_images variant; main already has the newer imagefiles snapshots and this breaks them
- PR #657 (REJECTED): bumps anthropic to 2.20.0; same deliberate <2 pin
- PR #669 (DUPLICATE): same #667 fix as 670; 670 handles env + saved key
- PR #677 (DUPLICATE): same #667 fix plus request_key refactor; 670 is the smaller complete one

## Отложенные (конфликты в исходниках, нужен разбор человеком)

#29, #31, #38, #103, #114, #118, #155, #159, #169, #179, #197, #201, #202, #212, #224, #231, #233, #235, #236, #241, #244, #246, #248, #249, #251, #252, #256, #261, #279, #283, #307, #309, #333, #340, #343, #351, #352, #363, #367, #378, #382, #397, #409, #414, #421, #444, #449, #452, #455, #462, #463, #465, #484, #486, #491, #495, #504, #522, #523, #543, #552, #554, #560, #562, #569, #571, #575, #577, #586, #590, #593, #594, #595, #596, #597, #598, #600, #604, #607, #611, #615, #621, #623, #629, #630, #635, #636, #639, #642, #654, #660, #671, #675, #686, #687, #688, #713, #736, #739, #747, #751, #757, #760, #765, #767, #769, #774

## Проверка

- `pyflakes src tests` чист; полный core-набор: 1013 passed в каждом из трёх шардов.
- По ходу разобрано и исправлено ~20 дефектов самих слияний (см. `git log` ветки: `tdbb045..integrate/batch1`).
- Ledger всех решений: `decisions.tsv` (320 строк, по одной на каждый открытый PR).
