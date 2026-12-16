# RLS в Supabase отключён: как проверить и исправить

[English version](../supabase-rls-disabled.md) · [Все руководства](README.md)

Если для таблицы, открытой через API Supabase, отключена построчная защита (row level security, RLS), любой обладатель публичного ключа может читать или менять её в пределах выданных таблице прав (grants). Публичный ключ виден в браузере по замыслу, поэтому защиту обеспечивают RLS и права.

## 1. Найдите таблицы без RLS

Выполните в SQL Editor. Запрос только читает системные таблицы.

```sql
select c.relname as table_name,
       c.relrowsecurity as rls_enabled,
       count(p.polname) as policies
from pg_class c
join pg_namespace n on n.oid = c.relnamespace
left join pg_policy p on p.polrelid = c.oid
where n.nspname = 'public' and c.relkind in ('r', 'p')
group by c.relname, c.relrowsecurity
order by c.relrowsecurity, c.relname;
```

| Результат | Что значит |
| --- | --- |
| `rls_enabled` = false | Доступ определяют только права таблицы. Проверьте её первой |
| true, 0 политик | Публичные роли API не получают строк. Приложение может выглядеть пустым |
| true, 1 и более политик | Прочитайте политики: они всё ещё могут разрешать всё |

Если через API открыты и другие схемы, кроме `public`, повторите запрос для них. Встроенный советник безопасности Supabase тоже показывает таблицы с проблемами RLS.

## 2. Найдите политики, которые разрешают всё

```sql
select tablename, policyname, cmd, roles, qual, with_check
from pg_policies
where schemaname = 'public'
  and (qual = 'true' or with_check = 'true');
```

Условие `true` допустимо для публичных данных, например каталога товаров. Для заказов, сообщений и профилей оно означает отсутствие ограничений внутри указанных ролей.

## 3. Закройте таблицу

Пример для таблицы `orders`, где владелец записан в `user_id`. Сначала попробуйте на копии проекта: включение RLS без подходящих политик скроет данные от приложения.

```sql
begin;

alter table public.orders enable row level security;

create policy "Users read own orders"
on public.orders for select
to authenticated
using ((select auth.uid()) = user_id);

create policy "Users create own orders"
on public.orders for insert
to authenticated
with check ((select auth.uid()) = user_id);

commit;
```

Изменение и удаление остаются закрытыми, пока вы не добавите политики для них. Политики объединяются через «или», поэтому старую разрешающую политику нужно удалить, иначе таблица останется открытой. Если пользователь может менять строку, отдельно защитите поля вроде цены, роли и статуса оплаты.

## 4. Проверьте снаружи

```bash
curl "https://YOUR_PROJECT.supabase.co/rest/v1/orders?select=*&limit=1" \
  -H "apikey: YOUR_PUBLISHABLE_KEY"
```

Для закрытой таблицы, в которой есть строки, ожидаемый ответ — `[]` или ошибка доступа. Если пришли данные, анонимный доступ открыт. Затем войдите двумя пользователями и убедитесь, что ни один не может прочитать, изменить или удалить строки другого.

## Что RLS не защищает

- **Секретные ключи.** Ключ `secret` или `service_role` обходит RLS, его место только на сервере.
- **Представления (views).** По умолчанию они могут обходить RLS исходных таблиц. В Postgres 15 и новее используйте `security_invoker = true`.
- **Функции.** Функции `security definer` работают с правами владельца и требуют собственных проверок.
- **Файлы.** В Storage отдельные политики.

Источник: [документация Supabase по RLS](https://supabase.com/docs/guides/database/postgres/row-level-security).

## Если данные уже были открыты

Закройте доступ, сохраните логи и установите, какие таблицы были открыты и с какого момента. Для персональных данных может действовать обязанность уведомить пользователей или регулятора, в некоторых странах с коротким сроком; обратитесь к юристу сразу.

Командным пространствам, общим записям и ролям администраторов примера выше недостаточно. Если проверить такие правила в команде некому, void0 предоставляет [инженера под контролем CTO](https://void0.dev/ru/ai-engineer), от $2 100 в месяц. Следующий шаг — [чек-лист безопасности](vibe-coding-security-checklist.md).
