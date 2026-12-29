Last updated: 2026-12-20

# مكتبة queria للغة APL

مكتبة queria للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `queria`.

## التثبيت

```
عمار مكتبة تحميل queria
```

أو من داخل مشروعك:

```apl
استورد queria
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `queria`، فلازم تكون متسطبة:

```
pip install queria
```

## الكلمات اللي بتضيفها

**258 عنصراً عربياً** (الدوال: 204، الثوابت: 54).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `كويريا_ابي_أساس_ورل` | `queria.api.base_url` | دالة |
| `كويريا_ابي_ابي_خطأ` | `queria.api.ApiError` | دالة |
| `كويريا_ابي_امبيجواوس_داتاسيت_خطأ` | `queria.api.AmbiguousDatasetError` | دالة |
| `كويريا_ابي_بارس_سلوج` | `queria.api.parse_slug` | دالة |
| `كويريا_ابي_بوبليك_ورل` | `queria.api.public_url` | دالة |
| `كويريا_ابي_داتاسيت` | `queria.api.Dataset` | دالة |
| `كويريا_ابي_داتاسيت_فروم_جسون` | `queria.api.Dataset.from_json` | دالة |
| `كويريا_ابي_فاليدات_اسم` | `queria.api.validate_name` | دالة |
| `كويريا_ابي_فاليدات_هاندل` | `queria.api.validate_handle` | دالة |
| `كويريا_ابي_كلينت` | `queria.api.Client` | دالة |
| `كويريا_ابي_كلينت_إنشاء_داتاسيت` | `queria.api.Client.create_dataset` | دالة |
| `كويريا_ابي_كلينت_إنشاء_ريبورت` | `queria.api.Client.create_report` | دالة |
| `كويريا_ابي_كلينت_احذف_داتاسيت` | `queria.api.Client.delete_dataset` | دالة |
| `كويريا_ابي_كلينت_احذف_ريبورت` | `queria.api.Client.delete_report` | دالة |
| `كويريا_ابي_كلينت_احذف_كومينت` | `queria.api.Client.delete_comment` | دالة |
| `كويريا_ابي_كلينت_بوت_ريبورت_يماج` | `queria.api.Client.put_report_image` | دالة |
| `كويريا_ابي_كلينت_تدفق` | `queria.api.Client.stream` | دالة |
| `كويريا_ابي_كلينت_جد_داتاسيت` | `queria.api.Client.find_dataset` | دالة |
| `كويريا_ابي_كلينت_جلب_ريبورت` | `queria.api.Client.get_report` | دالة |
| `كويريا_ابي_كلينت_حدّث_داتاسيت` | `queria.api.Client.update_dataset` | دالة |
| `كويريا_ابي_كلينت_حدّث_ريبورت` | `queria.api.Client.update_report` | دالة |
| `كويريا_ابي_كلينت_ريكويست` | `queria.api.Client.request` | دالة |
| `كويريا_ابي_كلينت_ضبط_ستار` | `queria.api.Client.set_star` | دالة |
| `كويريا_ابي_كلينت_ضبط_فولو` | `queria.api.Client.set_follow` | دالة |
| `كويريا_ابي_كلينت_فيتوريس` | `queria.api.Client.features` | دالة |
| `كويريا_ابي_كلينت_قائمة_داتاسيتس` | `queria.api.Client.list_datasets` | دالة |
| `كويريا_ابي_كلينت_قائمة_ريبورتس` | `queria.api.Client.list_reports` | دالة |
| `كويريا_ابي_كلينت_قائمة_ستارس` | `queria.api.Client.list_stars` | دالة |
| `كويريا_ابي_كلينت_قائمة_فولوينج` | `queria.api.Client.list_following` | دالة |
| `كويريا_ابي_كلينت_قائمة_كومينتس` | `queria.api.Client.list_comments` | دالة |
| `كويريا_اكتيونس_توكين_افيلابل` | `queria.actions_token.available` | دالة |
| `كويريا_اكتيونس_توكين_يكستشانج` | `queria.actions_token.exchange` | دالة |
| `كويريا_اوث_آخر_تشات` | `queria.auth.last_chat` | دالة |
| `كويريا_اوث_إعداد_مسار` | `queria.auth.config_path` | دالة |
| `كويريا_اوث_ادمين_توكين` | `queria.auth.admin_token` | دالة |
| `كويريا_اوث_اقرأ_إعداد` | `queria.auth.read_config` | دالة |
| `كويريا_اوث_امسح_توكين` | `queria.auth.clear_token` | دالة |
| `كويريا_اوث_ديفيك_يد` | `queria.auth.device_id` | دالة |
| `كويريا_اوث_ريسولف_توكين` | `queria.auth.resolve_token` | دالة |
| `كويريا_اوث_ضبط_آخر_تشات` | `queria.auth.set_last_chat` | دالة |
| `كويريا_اوث_ضبط_ادمين_توكين` | `queria.auth.set_admin_token` | دالة |
| `كويريا_اوث_ضبط_توكين` | `queria.auth.set_token` | دالة |
| `كويريا_اوث_فاليدات_توكين` | `queria.auth.validate_token` | دالة |
| `كويريا_تشات_أضف_بارسير` | `queria.chat.add_parser` | دالة |
| `كويريا_تشات_إنشاء_كونفيرساتيون` | `queria.chat.create_conversation` | دالة |
| `كويريا_تشات_ابسولوت` | `queria.chat.absolute` | دالة |
| `كويريا_تشات_اسك` | `queria.chat.ask` | دالة |
| `كويريا_تشات_انسوير` | `queria.chat.answer` | دالة |
| `كويريا_تشات_برينت_تابل` | `queria.chat.print_table` | دالة |
| `كويريا_تشات_تشات_ورل` | `queria.chat.chat_url` | دالة |
| `كويريا_تشات_تورن` | `queria.chat.turn` | دالة |
| `كويريا_تشات_شغّل` | `queria.chat.run` | دالة |
| `كويريا_تشات_شغّل_قائمة` | `queria.chat.run_list` | دالة |
| `كويريا_تشات_شو` | `queria.chat.show` | دالة |
| `كويريا_تشات_فيلور_من` | `queria.chat.failure_of` | دالة |
| `كويريا_تشات_كونفيرساتيون_من` | `queria.chat.conversation_of` | دالة |
| `كويريا_تشات_كويستيون_من` | `queria.chat.question_of` | دالة |
| `كويريا_تشات_يميت_جسون` | `queria.chat.emit_json` | دالة |
| `كويريا_تشات_ينتيراكتيف` | `queria.chat.interactive` | دالة |
| `كويريا_تيليميتري_اجينت_كونتيكست` | `queria.telemetry.agent_context` | دالة |
| `كويريا_تيليميتري_اسك_سقل_ونك` | `queria.telemetry.ask_sql_once` | دالة |
| `كويريا_تيليميتري_تراك_سقل` | `queria.telemetry.track_sql` | دالة |
| `كويريا_تيليميتري_تراك_كوماند` | `queria.telemetry.track_command` | دالة |
| `كويريا_تيليميتري_ديسابل` | `queria.telemetry.disable` | دالة |
| `كويريا_تيليميتري_ريدس_لوكال_فيليس` | `queria.telemetry.reads_local_files` | دالة |
| `كويريا_تيليميتري_ستريب_كومينتس` | `queria.telemetry.strip_comments` | دالة |
| `كويريا_تيليميتري_سقل_ينابليد` | `queria.telemetry.sql_enabled` | دالة |
| `كويريا_تيليميتري_شو_نوتيك_ونك` | `queria.telemetry.show_notice_once` | دالة |
| `كويريا_تيليميتري_ضبط_سقل` | `queria.telemetry.set_sql` | دالة |
| `كويريا_تيليميتري_ينابل` | `queria.telemetry.enable` | دالة |
| `كويريا_تيليميتري_ينابليد` | `queria.telemetry.enabled` | دالة |
| `كويريا_داتاسيت_فيرسيونس_أضف_بارسيرس` | `queria.dataset_versions.add_parsers` | دالة |
| `كويريا_داتاسيت_فيرسيونس_شغّل` | `queria.dataset_versions.run` | دالة |
| `كويريا_داتاسيت_فيرسيونس_شغّل_فيرسيونس` | `queria.dataset_versions.run_versions` | دالة |
| `كويريا_داتاسيت_كلون_أضف_بارسير` | `queria.dataset_clone.add_parser` | دالة |
| `كويريا_داتاسيت_كلون_شغّل` | `queria.dataset_clone.run` | دالة |
| `كويريا_داتاسيت_كلون_كلون_ارجس` | `queria.dataset_clone.clone_args` | دالة |
| `كويريا_داتاسيت_يسويس_أضف_بارسيرس` | `queria.dataset_issues.add_parsers` | دالة |
| `كويريا_داتاسيت_يسويس_شغّل` | `queria.dataset_issues.run` | دالة |
| `كويريا_دوكس_أساس_ورل` | `queria.docs.base_url` | دالة |
| `كويريا_دوكس_باج` | `queria.docs.page` | دالة |
| `كويريا_دوكس_بارس_فهرس` | `queria.docs.parse_index` | دالة |
| `كويريا_دوكس_دوكس_خطأ` | `queria.docs.DocsError` | دالة |
| `كويريا_دوكس_دوكس_نوت_فاوند` | `queria.docs.DocsNotFound` | دالة |
| `كويريا_دوكس_فهرس` | `queria.docs.index` | دالة |
| `كويريا_دوكس_فيتش` | `queria.docs.fetch` | دالة |
| `كويريا_دوكس_قسّم_لانجواج` | `queria.docs.split_language` | دالة |
| `كويريا_دوكس_نوت_فاوند_ميساج` | `queria.docs.not_found_message` | دالة |
| `كويريا_دوكس_نورماليز_اسم` | `queria.docs.normalize_name` | دالة |
| `كويريا_دوكس_ينتري` | `queria.docs.Entry` | دالة |
| `كويريا_ريبورتس_أضف_بارسير` | `queria.reports.add_parser` | دالة |
| `كويريا_ريبورتس_بارس_ريف` | `queria.reports.parse_ref` | دالة |
| `كويريا_ريبورتس_ريبورت_ورل` | `queria.reports.report_url` | دالة |
| `كويريا_ريبورتس_سلوج_فروم_مسار` | `queria.reports.slug_from_path` | دالة |
| `كويريا_ريبورتس_شغّل` | `queria.reports.run` | دالة |
| `كويريا_ريبورتس_شغّل_إنشاء` | `queria.reports.run_create` | دالة |
| `كويريا_ريبورتس_شغّل_احذف` | `queria.reports.run_delete` | دالة |
| `كويريا_ريبورتس_شغّل_افتح` | `queria.reports.run_open` | دالة |
| `كويريا_ريبورتس_شغّل_عرض` | `queria.reports.run_view` | دالة |
| `كويريا_ريبورتس_شغّل_قائمة` | `queria.reports.run_list` | دالة |
| `كويريا_ريبورتس_شغّل_يديت` | `queria.reports.run_edit` | دالة |
| `كويريا_ريبورتس_فاليدات_سلوج` | `queria.reports.validate_slug` | دالة |
| `كويريا_ريبورتس_فيجور_فيليس` | `queria.reports.figure_files` | دالة |
| `كويريا_ستاتوس_ستيب` | `queria.status.step` | دالة |
| `كويريا_ستاتوس_ويتينج` | `queria.status.waiting` | دالة |
| `كويريا_سكيلس_اجينت` | `queria.skills.Agent` | دالة |
| `كويريا_سكيلس_اجينت_ناميد` | `queria.skills.agent_named` | دالة |
| `كويريا_سكيلس_افتراضي_اجينتس` | `queria.skills.default_agents` | دالة |
| `كويريا_سكيلس_بروجيكت_روت` | `queria.skills.project_root` | دالة |
| `كويريا_سكيلس_تارجيت` | `queria.skills.Target` | دالة |
| `كويريا_سكيلس_تارجيتس_فور` | `queria.skills.targets_for` | دالة |
| `كويريا_سكيلس_حمّل` | `queria.skills.load` | دالة |
| `كويريا_سكيلس_سكيل` | `queria.skills.Skill` | دالة |
| `كويريا_سكيلس_سكيلس_خطأ` | `queria.skills.SkillsError` | دالة |
| `كويريا_سكيلس_فروم_فيليس` | `queria.skills.from_files` | دالة |
| `كويريا_سكيلس_نوت_فاوند_ميساج` | `queria.skills.not_found_message` | دالة |
| `كويريا_سكيلس_ينستال` | `queria.skills.install` | دالة |
| `كويريا_سوسيال_أضف_بارسير` | `queria.social.add_parser` | دالة |
| `كويريا_سوسيال_أضف_كومينت_بارسير` | `queria.social.add_comment_parser` | دالة |
| `كويريا_سوسيال_شغّل` | `queria.social.run` | دالة |
| `كويريا_سوسيال_شغّل_ستار_قائمة` | `queria.social.run_star_list` | دالة |
| `كويريا_سوسيال_شغّل_فولو_قائمة` | `queria.social.run_follow_list` | دالة |
| `كويريا_سوسيال_شغّل_كومينت_احذف` | `queria.social.run_comment_delete` | دالة |
| `كويريا_سوسيال_شغّل_كومينت_قائمة` | `queria.social.run_comment_list` | دالة |
| `كويريا_شارينج_أضف_بارسيرس` | `queria.sharing.add_parsers` | دالة |
| `كويريا_شارينج_شغّل` | `queria.sharing.run` | دالة |
| `كويريا_شارينج_شغّل_أضف` | `queria.sharing.run_add` | دالة |
| `كويريا_شارينج_شغّل_احذف` | `queria.sharing.run_remove` | دالة |
| `كويريا_شارينج_شغّل_ترانسفير` | `queria.sharing.run_transfer` | دالة |
| `كويريا_شارينج_شغّل_ريستريكت` | `queria.sharing.run_restrict` | دالة |
| `كويريا_شارينج_شغّل_قائمة` | `queria.sharing.run_list` | دالة |
| `كويريا_عروض_أضف_بارسيرس` | `queria.views.add_parsers` | دالة |
| `كويريا_عروض_شغّل` | `queria.views.run` | دالة |
| `كويريا_عروض_شغّل_إنشاء` | `queria.views.run_create` | دالة |
| `كويريا_عروض_شغّل_احذف` | `queria.views.run_delete` | دالة |
| `كويريا_عروض_شغّل_افتح` | `queria.views.run_open` | دالة |
| `كويريا_عروض_شغّل_عرض` | `queria.views.run_view` | دالة |
| `كويريا_عروض_شغّل_قائمة` | `queria.views.run_list` | دالة |
| `كويريا_عروض_شغّل_يديت` | `queria.views.run_edit` | دالة |
| `كويريا_عروض_كيند` | `queria.views.Kind` | دالة |
| `كويريا_فدل_كريدينتيال_إعداد_مسار` | `queria.fdl_credential.config_path` | دالة |
| `كويريا_فدل_كريدينتيال_انسوير` | `queria.fdl_credential.answer` | دالة |
| `كويريا_فدل_كريدينتيال_بارس` | `queria.fdl_credential.parse` | دالة |
| `كويريا_فدل_كريدينتيال_ريجيستير` | `queria.fdl_credential.register` | دالة |
| `كويريا_فدل_كريدينتيال_هيلبير_فور` | `queria.fdl_credential.helper_for` | دالة |
| `كويريا_فيدباك_بريفيو` | `queria.feedback.preview` | دالة |
| `كويريا_فيدباك_بويلد_بيلود` | `queria.feedback.build_payload` | دالة |
| `كويريا_فيدباك_سكروب_تشيك` | `queria.feedback.scrub_check` | دالة |
| `كويريا_فيدباك_سوبميت` | `queria.feedback.submit` | دالة |
| `كويريا_فيدباك_فيدباك_خطأ` | `queria.feedback.FeedbackError` | دالة |
| `كويريا_كاتالوج_بروفيليد_كولومن_روس` | `queria.catalog.profiled_column_rows` | دالة |
| `كويريا_كاتالوج_بوبليشيد_تابليس` | `queria.catalog.published_tables` | دالة |
| `كويريا_كاتالوج_تابل_ناميس` | `queria.catalog.table_names` | دالة |
| `كويريا_كاتالوج_تابليس` | `queria.catalog.tables` | دالة |
| `كويريا_كاتالوج_داتاسيت_روس` | `queria.catalog.dataset_rows` | دالة |
| `كويريا_كاتالوج_ستشيما_روس` | `queria.catalog.schema_rows` | دالة |
| `كويريا_كاتالوج_سيرتش` | `queria.catalog.search` | دالة |
| `كويريا_كاتالوج_سيرتش_روس` | `queria.catalog.search_rows` | دالة |
| `كويريا_كاتالوج_قائمة_داتاسيتس` | `queria.catalog.list_datasets` | دالة |
| `كويريا_كاتالوج_كاتالوج_خطأ` | `queria.catalog.CatalogError` | دالة |
| `كويريا_كاتالوج_كلينت` | `queria.catalog.Client` | دالة |
| `كويريا_كاتالوج_كلينت_بروفيل` | `queria.catalog.Client.profile` | دالة |
| `كويريا_كاتالوج_كلينت_ديكلاراتيون` | `queria.catalog.Client.declaration` | دالة |
| `كويريا_كاتالوج_كلينت_ريسولف` | `queria.catalog.Client.resolve` | دالة |
| `كويريا_كاتالوج_كلينت_سيرتش` | `queria.catalog.Client.search` | دالة |
| `كويريا_كاتالوج_كلينت_قائمة_داتاسيتس` | `queria.catalog.Client.list_datasets` | دالة |
| `كويريا_كاتالوج_كولومن_روس` | `queria.catalog.column_rows` | دالة |
| `كويريا_كاتالوج_كولومن_ريكوردس` | `queria.catalog.column_records` | دالة |
| `كويريا_كاتالوج_كولومنس` | `queria.catalog.columns` | دالة |
| `كويريا_كاتالوج_معلومات` | `queria.catalog.info` | دالة |
| `كويريا_كاتالوج_معلومات_روس` | `queria.catalog.info_rows` | دالة |
| `كويريا_كاتالوج_يفيري_تابل_روس` | `queria.catalog.every_table_rows` | دالة |
| `كويريا_كلي_بويلد_بارسير` | `queria.cli.build_parser` | دالة |
| `كويريا_كلي_فيل` | `queria.cli.fail` | دالة |
| `كويريا_كلي_مين` | `queria.cli.main` | دالة |
| `كويريا_كور_افتح_ابي` | `queria.core.open_api` | دالة |
| `كويريا_كور_افيلياتيون` | `queria.core.affiliation` | دالة |
| `كويريا_كور_بارس_داتاسيت_سبيك` | `queria.core.parse_dataset_spec` | دالة |
| `كويريا_كور_ريدس_كاتالوج_عروض` | `queria.core.reads_catalog_views` | دالة |
| `كويريا_كور_ستاتيمينت_عدد` | `queria.core.statement_count` | دالة |
| `كويريا_كور_سوماريز_سقل` | `queria.core.summarize_sql` | دالة |
| `كويريا_كور_فيرسيون` | `queria.core.version` | دالة |
| `كويريا_كور_كاتالوج_ورل_عند` | `queria.core.catalog_url_at` | دالة |
| `كويريا_كور_كونيكت` | `queria.core.connect` | دالة |
| `كويريا_كور_كونيكتيون` | `queria.core.Connection` | دالة |
| `كويريا_كور_كونيكتيون_أغلق` | `queria.core.Connection.close` | دالة |
| `كويريا_كور_كونيكتيون_اتاتش` | `queria.core.Connection.attach` | دالة |
| `كويريا_كور_كونيكتيون_سقل` | `queria.core.Connection.sql` | دالة |
| `كويريا_كور_كونيكتيون_يكسيكوت` | `queria.core.Connection.execute` | دالة |
| `كويريا_كور_كونيكتيون_ينتيروبت` | `queria.core.Connection.interrupt` | دالة |
| `كويريا_كور_معدل_حد_خطأ` | `queria.core.RateLimitError` | دالة |
| `كويريا_كور_نو_سوتش_تابل_ميساج` | `queria.core.no_such_table_message` | دالة |
| `كويريا_كور_نو_سوتش_داتاسيت_خطأ` | `queria.core.NoSuchDatasetError` | دالة |
| `كويريا_كور_نو_سوتش_داتاسيت_ميساج` | `queria.core.no_such_dataset_message` | دالة |
| `كويريا_كور_هل_اقرأ_فقط` | `queria.core.is_read_only` | دالة |
| `كويريا_كور_وسير_اجينت_فور` | `queria.core.user_agent_for` | دالة |
| `كويريا_كور_يكسترا_هيديرس` | `queria.core.extra_headers` | دالة |
| `كويريا_لوجين_شغّل` | `queria.login.run` | دالة |
| `كويريا_ماناج_ريموت_ورل` | `queria.manage.remote_url` | دالة |
| `كويريا_ماناج_شغّل` | `queria.manage.run` | دالة |
| `كويريا_ماناج_شغّل_إنشاء` | `queria.manage.run_create` | دالة |
| `كويريا_ماناج_شغّل_احذف` | `queria.manage.run_delete` | دالة |
| `كويريا_ماناج_شغّل_يديت` | `queria.manage.run_edit` | دالة |
| `كويريا_ماناج_كوماند_خطأ` | `queria.manage.CommandError` | دالة |
| `كويريا_ابي_ENV_API_URL` | `queria.api.ENV_API_URL` | ثابت |
| `كويريا_ابي_افتراضي_API_URL` | `queria.api.DEFAULT_API_URL` | ثابت |
| `كويريا_ابي_ترانسينت_باكوف_S` | `queria.api.TRANSIENT_BACKOFF_S` | ثابت |
| `كويريا_ابي_ترانسينت_محاولات` | `queria.api.TRANSIENT_ATTEMPTS` | ثابت |
| `كويريا_افتراضي_ستوراج` | `queria.DEFAULT_STORAGE` | ثابت |
| `كويريا_اكتيونس_توكين_اودينك` | `queria.actions_token.AUDIENCE` | ثابت |
| `كويريا_اكتيونس_توكين_مارجين_S` | `queria.actions_token.MARGIN_S` | ثابت |
| `كويريا_اوث_ADMIN_TOKEN_KEY` | `queria.auth.ADMIN_TOKEN_KEY` | ثابت |
| `كويريا_اوث_ADMIN_ينتهي_KEY` | `queria.auth.ADMIN_EXPIRES_KEY` | ثابت |
| `كويريا_اوث_CHAT_كونفيرساتيون_KEY` | `queria.auth.CHAT_CONVERSATION_KEY` | ثابت |
| `كويريا_اوث_ENV_VAR` | `queria.auth.ENV_VAR` | ثابت |
| `كويريا_تشات_TABLE_ROWS` | `queria.chat.TABLE_ROWS` | ثابت |
| `كويريا_تيليميتري_SQL_KEY` | `queria.telemetry.SQL_KEY` | ثابت |
| `كويريا_تيليميتري_SQL_كويستيون` | `queria.telemetry.SQL_QUESTION` | ثابت |
| `كويريا_تيليميتري_افتراضي_يندبوينت` | `queria.telemetry.DEFAULT_ENDPOINT` | ثابت |
| `كويريا_تيليميتري_نوتيك` | `queria.telemetry.NOTICE` | ثابت |
| `كويريا_دوكس_ENV_DOCS_URL` | `queria.docs.ENV_DOCS_URL` | ثابت |
| `كويريا_دوكس_ROOT_NAME` | `queria.docs.ROOT_NAME` | ثابت |
| `كويريا_دوكس_افتراضي_DOCS_URL` | `queria.docs.DEFAULT_DOCS_URL` | ثابت |
| `كويريا_دوكس_افتراضي_لانجواج` | `queria.docs.DEFAULT_LANGUAGE` | ثابت |
| `كويريا_ريبورتس_OG_IMAGE_NAME` | `queria.reports.OG_IMAGE_NAME` | ثابت |
| `كويريا_ريبورتس_SLUG_MAX_طول` | `queria.reports.SLUG_MAX_LENGTH` | ثابت |
| `كويريا_سكيلس_TYPE_تشيكينج` | `queria.skills.TYPE_CHECKING` | ثابت |
| `كويريا_سكيلس_ستاتوس_بلوكيد` | `queria.skills.STATUS_BLOCKED` | ثابت |
| `كويريا_سكيلس_ستاتوس_سيملينك` | `queria.skills.STATUS_SYMLINK` | ثابت |
| `كويريا_سكيلس_ستاتوس_وبداتيد` | `queria.skills.STATUS_UPDATED` | ثابت |
| `كويريا_سكيلس_ستاتوس_وكوبيد` | `queria.skills.STATUS_OCCUPIED` | ثابت |
| `كويريا_سكيلس_ستاتوس_ونتشانجيد` | `queria.skills.STATUS_UNCHANGED` | ثابت |
| `كويريا_سكيلس_ستاتوس_ينستاليد` | `queria.skills.STATUS_INSTALLED` | ثابت |
| `كويريا_شارينج_ADMIN_SCOPE_HINT` | `queria.sharing.ADMIN_SCOPE_HINT` | ثابت |
| `كويريا_فدل_كريدينتيال_هيلبير` | `queria.fdl_credential.HELPER` | ثابت |
| `كويريا_فدل_كريدينتيال_وسيرنام` | `queria.fdl_credential.USERNAME` | ثابت |
| `كويريا_فيدباك_MAX_ميساج_CHARS` | `queria.feedback.MAX_MESSAGE_CHARS` | ثابت |
| `كويريا_فيدباك_افتراضي_KIND` | `queria.feedback.DEFAULT_KIND` | ثابت |
| `كويريا_فيدباك_افتراضي_يندبوينت` | `queria.feedback.DEFAULT_ENDPOINT` | ثابت |
| `كويريا_فيدباك_بريفاسي_URL` | `queria.feedback.PRIVACY_URL` | ثابت |
| `كويريا_كاتالوج_PAGE_SIZE` | `queria.catalog.PAGE_SIZE` | ثابت |
| `كويريا_كاتالوج_ليستيد_قيم` | `queria.catalog.LISTED_VALUES` | ثابت |
| `كويريا_كلي_ENV_ERROR_فورمات` | `queria.cli.ENV_ERROR_FORMAT` | ثابت |
| `كويريا_كلي_MIN_كولومن_WIDTH` | `queria.cli.MIN_COLUMN_WIDTH` | ثابت |
| `كويريا_كلي_SQL_مهلة_ERROR` | `queria.cli.SQL_TIMEOUT_ERROR` | ثابت |
| `كويريا_كور_ENV_EXTRA_هيديرس` | `queria.core.ENV_EXTRA_HEADERS` | ثابت |
| `كويريا_كور_MAX_AUTO_اتاتش` | `queria.core.MAX_AUTO_ATTACH` | ثابت |
| `كويريا_كور_MULTI_ستاتيمينت_ERROR` | `queria.core.MULTI_STATEMENT_ERROR` | ثابت |
| `كويريا_كور_PRO_ريكويريد_ميساج` | `queria.core.PRO_REQUIRED_MESSAGE` | ثابت |
| `كويريا_كور_RATE_LIMIT_ميساج` | `queria.core.RATE_LIMIT_MESSAGE` | ثابت |
| `كويريا_كور_افتراضي_ستوراج` | `queria.core.DEFAULT_STORAGE` | ثابت |
| `كويريا_كور_ريدونلي_ERROR` | `queria.core.READONLY_ERROR` | ثابت |
| `كويريا_كور_كاتالوج_VIEW_NOTE` | `queria.core.CATALOG_VIEW_NOTE` | ثابت |
| `كويريا_لوجين_ENV_LOGIN_URL` | `queria.login.ENV_LOGIN_URL` | ثابت |
| `كويريا_لوجين_NOT_ينتيراكتيف` | `queria.login.NOT_INTERACTIVE` | ثابت |
| `كويريا_لوجين_افتراضي_LOGIN_URL` | `queria.login.DEFAULT_LOGIN_URL` | ثابت |
| `كويريا_ماناج_PURGE_راوندس` | `queria.manage.PURGE_ROUNDS` | ثابت |
| `كويريا_ماناج_هاندل_ريكويريد` | `queria.manage.HANDLE_REQUIRED` | ثابت |
