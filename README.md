Last updated: 2026-12-05

# مكتبة bpyutils للغة APL

مكتبة bpyutils للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `bpyutils`.

## التثبيت

```
عمار مكتبة تحميل bpyutils
```

أو من داخل مشروعك:

```apl
استورد bpyutils
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `bpyutils`، فلازم تكون متسطبة:

```
pip install bpyutils
```

## الكلمات اللي بتضيفها

**223 عنصراً عربياً** (الدوال: 176، الثوابت: 47).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `بيوتيلس_إعداد_جلب_إعداد_مسار` | `bpyutils.config.get_config_path` | دالة |
| `بيوتيلس_إعداد_سيتينجس` | `bpyutils.config.Settings` | دالة |
| `بيوتيلس_إعداد_سيتينجس_إلى_قاموس` | `bpyutils.config.Settings.to_dict` | دالة |
| `بيوتيلس_إعداد_سيتينجس_جلب` | `bpyutils.config.Settings.get` | دالة |
| `بيوتيلس_إعداد_سيتينجس_ضبط` | `bpyutils.config.Settings.set` | دالة |
| `بيوتيلس_إعداد_كونفيجوراتيون` | `bpyutils.config.Configuration` | دالة |
| `بيوتيلس_إعداد_كونفيجوراتيون_اقرأ` | `bpyutils.config.Configuration.read` | دالة |
| `بيوتيلس_إعداد_كونفيجوراتيون_اكتب` | `bpyutils.config.Configuration.write` | دالة |
| `بيوتيلس_إعداد_كونفيجوراتيون_جلب` | `bpyutils.config.Configuration.get` | دالة |
| `بيوتيلس_إعداد_كونفيجوراتيون_ضبط` | `bpyutils.config.Configuration.set` | دالة |
| `بيوتيلس_إعداد_ينفيرونمينت` | `bpyutils.config.environment` | دالة |
| `بيوتيلس_ابي_أساس_أساس_API` | `bpyutils.api.base.BaseAPI` | دالة |
| `بيوتيلس_ابي_أساس_أساس_API_احذف` | `bpyutils.api.base.BaseAPI.delete` | دالة |
| `بيوتيلس_ابي_أساس_أساس_API_بوت` | `bpyutils.api.base.BaseAPI.put` | دالة |
| `بيوتيلس_ابي_أساس_أساس_API_بوست` | `bpyutils.api.base.BaseAPI.post` | دالة |
| `بيوتيلس_ابي_أساس_أساس_API_بينج` | `bpyutils.api.base.BaseAPI.ping` | دالة |
| `بيوتيلس_ابي_أساس_أساس_API_جلب` | `bpyutils.api.base.BaseAPI.get` | دالة |
| `بيوتيلس_ابي_أساس_أساس_API_ريكويست` | `bpyutils.api.base.BaseAPI.request` | دالة |
| `بيوتيلس_ابي_جيثوب_جيت_هوب` | `bpyutils.api.github.GitHub` | دالة |
| `بيوتيلس_ابي_جيثوب_جيت_هوب_بر` | `bpyutils.api.github.GitHub.pr` | دالة |
| `بيوتيلس_ابي_جيثوب_جيت_هوب_ريبو` | `bpyutils.api.github.GitHub.repo` | دالة |
| `بيوتيلس_استثناء_B_بي_وتيلس_خطأ` | `bpyutils.exception.BPyUtilsError` | دالة |
| `بيوتيلس_استثناء_بوبين_خطأ` | `bpyutils.exception.PopenError` | دالة |
| `بيوتيلس_استثناء_ديبيندينسي_نوت_فاوند_خطأ` | `bpyutils.exception.DependencyNotFoundError` | دالة |
| `بيوتيلس_باراليل_أساس_بول` | `bpyutils.parallel.BasePool` | دالة |
| `بيوتيلس_باراليل_بول` | `bpyutils.parallel.pool` | دالة |
| `بيوتيلس_باراليل_بول_ميكسين` | `bpyutils.parallel.PoolMixin` | دالة |
| `بيوتيلس_باراليل_بول_ميكسين_لماب` | `bpyutils.parallel.PoolMixin.lmap` | دالة |
| `بيوتيلس_باراليل_نو_دايمون_بول` | `bpyutils.parallel.NoDaemonPool` | دالة |
| `بيوتيلس_باراليل_نو_دايمون_بول_2` | `bpyutils.parallel.no_daemon_pool` | دالة |
| `بيوتيلس_باراليل_نو_دايمون_بول_أغلق` | `bpyutils.parallel.NoDaemonPool.close` | دالة |
| `بيوتيلس_باراليل_نو_دايمون_بول_اربط` | `bpyutils.parallel.NoDaemonPool.join` | دالة |
| `بيوتيلس_باراليل_نو_دايمون_بول_تيرمينات` | `bpyutils.parallel.NoDaemonPool.terminate` | دالة |
| `بيوتيلس_باراليل_نو_دايمون_بول_يماب` | `bpyutils.parallel.NoDaemonPool.imap` | دالة |
| `بيوتيلس_باراليل_نو_دايمون_بول_يماب_ونورديريد` | `bpyutils.parallel.NoDaemonPool.imap_unordered` | دالة |
| `بيوتيلس_تابل_تابل` | `bpyutils.table.Table` | دالة |
| `بيوتيلس_تابل_تابل_أدرج` | `bpyutils.table.Table.insert` | دالة |
| `بيوتيلس_تابل_تابل_ريندير` | `bpyutils.table.Table.render` | دالة |
| `بيوتيلس_تابل_جدولة` | `bpyutils.table.tabulate` | دالة |
| `بيوتيلس_تري_نود` | `bpyutils.tree.Node` | دالة |
| `بيوتيلس_تري_نود_أضف_تشيلد` | `bpyutils.tree.Node.add_child` | دالة |
| `بيوتيلس_تري_نود_أضف_تشيلدرين` | `bpyutils.tree.Node.add_children` | دالة |
| `بيوتيلس_تري_نود_إلى_جسون` | `bpyutils.tree.Node.to_json` | دالة |
| `بيوتيلس_تري_نود_إلى_قاموس` | `bpyutils.tree.Node.to_dict` | دالة |
| `بيوتيلس_تري_نود_جد` | `bpyutils.tree.Node.find` | دالة |
| `بيوتيلس_تري_نود_ريندير` | `bpyutils.tree.Node.render` | دالة |
| `بيوتيلس_تعريب_ريجيستير` | `bpyutils.i18n.register` | دالة |
| `بيوتيلس_تعريب_وتيل_جلب_لغة` | `bpyutils.i18n.util.get_locale` | دالة |
| `بيوتيلس_تعريب_وتيل_جينيرات_ترانسلاتيونس` | `bpyutils.i18n.util.generate_translations` | دالة |
| `بيوتيلس_جلب_فيرسيون_نص` | `bpyutils.get_version_str` | دالة |
| `بيوتيلس_دب_DB` | `bpyutils.db.DB` | دالة |
| `بيوتيلس_دب_DB_فروم_ملف` | `bpyutils.db.DB.from_file` | دالة |
| `بيوتيلس_دب_DB_كونيكت` | `bpyutils.db.DB.connect` | دالة |
| `بيوتيلس_دب_DB_كويري` | `bpyutils.db.DB.query` | دالة |
| `بيوتيلس_دب_تابل` | `bpyutils.db.Table` | دالة |
| `بيوتيلس_دب_تابل_أدرج` | `bpyutils.db.Table.insert` | دالة |
| `بيوتيلس_دب_تابل_أضف_كولومنس` | `bpyutils.db.Table.add_columns` | دالة |
| `بيوتيلس_دب_تابل_إنشاء` | `bpyutils.db.Table.create` | دالة |
| `بيوتيلس_دب_تابل_كل` | `bpyutils.db.Table.all` | دالة |
| `بيوتيلس_دب_جلب_كونيكتيون` | `bpyutils.db.get_connection` | دالة |
| `بيوتيلس_دب_ديتيكت_دتيب` | `bpyutils.db.detect_dtype` | دالة |
| `بيوتيلس_دب_شغّل_دب_شيل` | `bpyutils.db.run_db_shell` | دالة |
| `بيوتيلس_ذاكرة_مؤقتة_ذاكرة_مؤقتة` | `bpyutils.cache.Cache` | دالة |
| `بيوتيلس_ذاكرة_مؤقتة_ذاكرة_مؤقتة_إنشاء` | `bpyutils.cache.Cache.create` | دالة |
| `بيوتيلس_ريكويست_بوست` | `bpyutils.request.post` | دالة |
| `بيوتيلس_ريكويست_جلب` | `bpyutils.request.get` | دالة |
| `بيوتيلس_ريكويست_ريسبونس_ريسبونس` | `bpyutils.request.response.Response` | دالة |
| `بيوتيلس_ريكويست_ريسبونس_ريسبونس_جسون` | `bpyutils.request.response.Response.json` | دالة |
| `بيوتيلس_ريكويست_ريسبونس_ريسبونس_ريس_فور_ستاتوس` | `bpyutils.request.response.Response.raise_for_status` | دالة |
| `بيوتيلس_سجل_جلب_لوجير` | `bpyutils.log.get_logger` | دالة |
| `بيوتيلس_سجل_سجل_فورماتير` | `bpyutils.log.LogFormatter` | دالة |
| `بيوتيلس_سجل_سجل_فورماتير_فورمات` | `bpyutils.log.LogFormatter.format` | دالة |
| `بيوتيلس_سجل_سوكسيس` | `bpyutils.log.success` | دالة |
| `بيوتيلس_كلي_فورماتير_ارجومينت_بارسير_فورماتير` | `bpyutils.cli.formatter.ArgumentParserFormatter` | دالة |
| `بيوتيلس_كلي_كوماند` | `bpyutils.cli.command` | دالة |
| `بيوتيلس_كلي_وتيل_أضف_جيثوب_ارجس` | `bpyutils.cli.util.add_github_args` | دالة |
| `بيوتيلس_كلي_وتيل_فورمات` | `bpyutils.cli.util.format` | دالة |
| `بيوتيلس_كلي_وتيل_كونفيرم` | `bpyutils.cli.util.confirm` | دالة |
| `بيوتيلس_كلي_وتيل_يتشو` | `bpyutils.cli.util.echo` | دالة |
| `بيوتيلس_كوماندس_إلى_بارامس` | `bpyutils.commands.to_params` | دالة |
| `بيوتيلس_كوماندس_فورمات_بارامس` | `bpyutils.commands.format_params` | دالة |
| `بيوتيلس_كوماندس_وتيل_جمّع_كوماندس` | `bpyutils.commands.util.group_commands` | دالة |
| `بيوتيلس_كوماندس_وتيل_كلي_فورمات` | `bpyutils.commands.util.cli_format` | دالة |
| `بيوتيلس_موديل_أساس_أساس_وبجيكت` | `bpyutils.model.base.BaseObject` | دالة |
| `بيوتيلس_موديل_باكاج_باكاج` | `bpyutils.model.package.Package` | دالة |
| `بيوتيلس_موديل_باكاج_باكاج_فروم_مسار` | `bpyutils.model.package.Package.from_path` | دالة |
| `بيوتيلس_وتيل_أنواع_اوتو_تيبيكاست` | `bpyutils.util.types.auto_typecast` | دالة |
| `بيوتيلس_وتيل_أنواع_بويلد_فن` | `bpyutils.util.types.build_fn` | دالة |
| `بيوتيلس_وتيل_أنواع_جلب_فونكتيون_ارجومينتس` | `bpyutils.util.types.get_function_arguments` | دالة |
| `بيوتيلس_وتيل_اري_تشونكيفي` | `bpyutils.util.array.chunkify` | دالة |
| `بيوتيلس_وتيل_اري_جد` | `bpyutils.util.array.find` | دالة |
| `بيوتيلس_وتيل_اري_جمّع_حسب` | `bpyutils.util.array.group_by` | دالة |
| `بيوتيلس_وتيل_اري_سطّح` | `bpyutils.util.array.flatten` | دالة |
| `بيوتيلس_وتيل_اري_سكواش` | `bpyutils.util.array.squash` | دالة |
| `بيوتيلس_وتيل_اري_سيكوينسيفي` | `bpyutils.util.array.sequencify` | دالة |
| `بيوتيلس_وتيل_اري_كليب` | `bpyutils.util.array.clip` | دالة |
| `بيوتيلس_وتيل_اري_كومباكت` | `bpyutils.util.array.compact` | دالة |
| `بيوتيلس_وتيل_بروكسي_إلى_ادر` | `bpyutils.util.proxy.to_addr` | دالة |
| `بيوتيلس_وتيل_بروكسي_جلب_عشوائي_بروكسي` | `bpyutils.util.proxy.get_random_proxy` | دالة |
| `بيوتيلس_وتيل_بروكسي_جلب_عشوائي_ريكويستس_بروكسيس` | `bpyutils.util.proxy.get_random_requests_proxies` | دالة |
| `بيوتيلس_وتيل_بروكسي_ساف` | `bpyutils.util.proxy.save` | دالة |
| `بيوتيلس_وتيل_بروكسي_فيتش` | `bpyutils.util.proxy.fetch` | دالة |
| `بيوتيلس_وتيل_تاريخ_ووقت_تشيك_تاريخ_ووقت_فورمات` | `bpyutils.util.datetime.check_datetime_format` | دالة |
| `بيوتيلس_وتيل_تاريخ_ووقت_جلب_تيميستامب_نص` | `bpyutils.util.datetime.get_timestamp_str` | دالة |
| `بيوتيلس_وتيل_جوبس_شغّل_جوب` | `bpyutils.util.jobs.run_job` | دالة |
| `بيوتيلس_وتيل_جوبس_شغّل_كل` | `bpyutils.util.jobs.run_all` | دالة |
| `بيوتيلس_وتيل_جيت_حدّث_جيت_ريبو` | `bpyutils.util.git.update_git_repo` | دالة |
| `بيوتيلس_وتيل_جيت_ريسولف_جيت_ورل` | `bpyutils.util.git.resolve_git_url` | دالة |
| `بيوتيلس_وتيل_جيت_سيتوب_جيت_ريبو` | `bpyutils.util.git.setup_git_repo` | دالة |
| `بيوتيلس_وتيل_جيت_كوميت` | `bpyutils.util.git.commit` | دالة |
| `بيوتيلس_وتيل_خطأ_بريتي_برينت_خطأ` | `bpyutils.util.error.pretty_print_error` | دالة |
| `بيوتيلس_وتيل_دوك_بيثون_ملف_بارسير` | `bpyutils.util.doc.PythonFileParser` | دالة |
| `بيوتيلس_وتيل_دوك_جينيرات_دوكس` | `bpyutils.util.doc.generate_docs` | دالة |
| `بيوتيلس_وتيل_دوك_دوك_جينيراتور` | `bpyutils.util.doc.DocGenerator` | دالة |
| `بيوتيلس_وتيل_دوك_دوك_جينيراتور_فيسيت_فونكتيون_ديف` | `bpyutils.util.doc.DocGenerator.visit_FunctionDef` | دالة |
| `بيوتيلس_وتيل_دوك_دوك_جينيراتور_فيسيت_كلاس_ديف` | `bpyutils.util.doc.DocGenerator.visit_ClassDef` | دالة |
| `بيوتيلس_وتيل_دوك_نود_فيتشير` | `bpyutils.util.doc.NodeFetcher` | دالة |
| `بيوتيلس_وتيل_دوك_نود_فيتشير_فيسيت_فونكتيون_ديف` | `bpyutils.util.doc.NodeFetcher.visit_FunctionDef` | دالة |
| `بيوتيلس_وتيل_دوك_نود_فيتشير_فيسيت_يمبورت` | `bpyutils.util.doc.NodeFetcher.visit_Import` | دالة |
| `بيوتيلس_وتيل_دوك_نود_فيتشير_فيسيت_يمبورت_فروم` | `bpyutils.util.doc.NodeFetcher.visit_ImportFrom` | دالة |
| `بيوتيلس_وتيل_ريكويست_بروكسي_جريكويست` | `bpyutils.util.request.proxy_grequest` | دالة |
| `بيوتيلس_وتيل_ريكويست_بروكسي_ريكويست` | `bpyutils.util.request.proxy_request` | دالة |
| `بيوتيلس_وتيل_ريكويست_تشيك_ورل` | `bpyutils.util.request.check_url` | دالة |
| `بيوتيلس_وتيل_ريكويست_دونلود_ملف` | `bpyutils.util.request.download_file` | دالة |
| `بيوتيلس_وتيل_سيستيم_أساس_شيل` | `bpyutils.util.system.BaseShell` | دالة |
| `بيوتيلس_وتيل_سيستيم_احذف` | `bpyutils.util.system.remove` | دالة |
| `بيوتيلس_وتيل_سيستيم_اقرأ` | `bpyutils.util.system.read` | دالة |
| `بيوتيلس_وتيل_سيستيم_اكتب` | `bpyutils.util.system.write` | دالة |
| `بيوتيلس_وتيل_سيستيم_انسخ` | `bpyutils.util.system.copy` | دالة |
| `بيوتيلس_وتيل_سيستيم_باردير` | `bpyutils.util.system.pardir` | دالة |
| `بيوتيلس_وتيل_سيستيم_بوبين` | `bpyutils.util.system.popen` | دالة |
| `بيوتيلس_وتيل_سيستيم_تاوتش` | `bpyutils.util.system.touch` | دالة |
| `بيوتيلس_وتيل_سيستيم_تشيك_جزيب` | `bpyutils.util.system.check_gzip` | دالة |
| `بيوتيلس_وتيل_سيستيم_تشيك_مسار` | `bpyutils.util.system.check_path` | دالة |
| `بيوتيلس_وتيل_سيستيم_جلب_باسينام` | `bpyutils.util.system.get_basename` | دالة |
| `بيوتيلس_وتيل_سيستيم_جلب_فيليس` | `bpyutils.util.system.get_files` | دالة |
| `بيوتيلس_وتيل_سيستيم_جلب_وس` | `bpyutils.util.system.get_os` | دالة |
| `بيوتيلس_وتيل_سيستيم_شيل_ينفيرونمينت` | `bpyutils.util.system.ShellEnvironment` | دالة |
| `بيوتيلس_وتيل_سيستيم_فك_الضم` | `bpyutils.util.system.unzip` | دالة |
| `بيوتيلس_وتيل_سيستيم_قائمة_تري` | `bpyutils.util.system.list_tree` | دالة |
| `بيوتيلس_وتيل_سيستيم_ماك_ارتشيف` | `bpyutils.util.system.make_archive` | دالة |
| `بيوتيلس_وتيل_سيستيم_ماك_تيمب_دير` | `bpyutils.util.system.make_temp_dir` | دالة |
| `بيوتيلس_وتيل_سيستيم_ماك_تيمب_ملف` | `bpyutils.util.system.make_temp_file` | دالة |
| `بيوتيلس_وتيل_سيستيم_ماكيباث` | `bpyutils.util.system.makepath` | دالة |
| `بيوتيلس_وتيل_سيستيم_ماكيديرس` | `bpyutils.util.system.makedirs` | دالة |
| `بيوتيلس_وتيل_سيستيم_موف` | `bpyutils.util.system.move` | دالة |
| `بيوتيلس_وتيل_سيستيم_والك` | `bpyutils.util.system.walk` | دالة |
| `بيوتيلس_وتيل_سيستيم_وهيتش` | `bpyutils.util.system.which` | دالة |
| `بيوتيلس_وتيل_سيستيم_يكستراكت_كل` | `bpyutils.util.system.extract_all` | دالة |
| `بيوتيلس_وتيل_كلي_فورمات` | `bpyutils.util.cli.format` | دالة |
| `بيوتيلس_وتيل_كلي_كونفيرم` | `bpyutils.util.cli.confirm` | دالة |
| `بيوتيلس_وتيل_مل_جلب_بيانات_دير` | `bpyutils.util.ml.get_data_dir` | دالة |
| `بيوتيلس_وتيل_مل_جلب_داتاسيت_تاج` | `bpyutils.util.ml.get_dataset_tag` | دالة |
| `بيوتيلس_وتيل_نص_بلوراليز` | `bpyutils.util.string.pluralize` | دالة |
| `بيوتيلس_وتيل_نص_تب` | `bpyutils.util.string.tb` | دالة |
| `بيوتيلس_وتيل_نص_تشيك_ورل` | `bpyutils.util.string.check_url` | دالة |
| `بيوتيلس_وتيل_نص_جلب_عشوائي_نص` | `bpyutils.util.string.get_random_str` | دالة |
| `بيوتيلس_وتيل_نص_ساف_ديكود` | `bpyutils.util.string.safe_decode` | دالة |
| `بيوتيلس_وتيل_نص_ساف_ينكود` | `bpyutils.util.string.safe_encode` | دالة |
| `بيوتيلس_وتيل_نص_سانيتيز_نص` | `bpyutils.util.string.sanitize_text` | دالة |
| `بيوتيلس_وتيل_نص_سانيتيز_هتمل` | `bpyutils.util.string.sanitize_html` | دالة |
| `بيوتيلس_وتيل_نص_ستريب` | `bpyutils.util.string.strip` | دالة |
| `بيوتيلس_وتيل_نص_ستريب_انسي` | `bpyutils.util.string.strip_ansi` | دالة |
| `بيوتيلس_وتيل_نص_كابيتاليز` | `bpyutils.util.string.capitalize` | دالة |
| `بيوتيلس_وتيل_نص_كيباب_كاس` | `bpyutils.util.string.kebab_case` | دالة |
| `بيوتيلس_وتيل_نص_لوير` | `bpyutils.util.string.lower` | دالة |
| `بيوتيلس_وتيل_نص_نل` | `bpyutils.util.string.nl` | دالة |
| `بيوتيلس_وتيل_نص_وبير` | `bpyutils.util.string.upper` | دالة |
| `بيوتيلس_وتيل_نص_يليبسيس` | `bpyutils.util.string.ellipsis` | دالة |
| `بيوتيلس_وتيل_يمبورتس_هاندلير_ريجيستري` | `bpyutils.util.imports.HandlerRegistry` | دالة |
| `بيوتيلس_وتيل_يمبورتس_يمبورت_هاندلير` | `bpyutils.util.imports.import_handler` | دالة |
| `بيوتيلس_وتيل_يمبورتس_يمبورت_ور_ريس` | `bpyutils.util.imports.import_or_raise` | دالة |
| `بيوتيلس_وتيل_ينفيرون_جيتينف` | `bpyutils.util.environ.getenv` | دالة |
| `بيوتيلس_وتيل_ينفيرون_جيتينفار` | `bpyutils.util.environ.getenvvar` | دالة |
| `بيوتيلس_وتيل_ينفيرون_سيتينف` | `bpyutils.util.environ.setenv` | دالة |
| `بيوتيلس_وتيل_ينفيرون_قيمة_إلى_ينفال` | `bpyutils.util.environ.value_to_envval` | دالة |
| `بيوتيلس_إعداد_NAME` | `bpyutils.config.NAME` | ثابت |
| `بيوتيلس_باراليل_USE_بروسيس_POOL_يكسيكوتور` | `bpyutils.parallel.USE_PROCESS_POOL_EXECUTOR` | ثابت |
| `بيوتيلس_سجل_CYAN` | `bpyutils.log.CYAN` | ثابت |
| `بيوتيلس_سجل_DEBUG` | `bpyutils.log.DEBUG` | ثابت |
| `بيوتيلس_سجل_ERROR` | `bpyutils.log.ERROR` | ثابت |
| `بيوتيلس_سجل_GRAY` | `bpyutils.log.GRAY` | ثابت |
| `بيوتيلس_سجل_INFO` | `bpyutils.log.INFO` | ثابت |
| `بيوتيلس_سجل_NAME` | `bpyutils.log.NAME` | ثابت |
| `بيوتيلس_سجل_سوكسيس_2` | `bpyutils.log.SUCCESS` | ثابت |
| `بيوتيلس_سجل_كريتيكال` | `bpyutils.log.CRITICAL` | ثابت |
| `بيوتيلس_سجل_نوتسيت` | `bpyutils.log.NOTSET` | ثابت |
| `بيوتيلس_سجل_وارنينج` | `bpyutils.log.WARNING` | ثابت |
| `بيوتيلس_سجل_ورانج` | `bpyutils.log.ORANGE` | ثابت |
| `بيوتيلس_كلي_BOLD` | `bpyutils.cli.BOLD` | ثابت |
| `بيوتيلس_كلي_CLEAR` | `bpyutils.cli.CLEAR` | ثابت |
| `بيوتيلس_كلي_CYAN` | `bpyutils.cli.CYAN` | ثابت |
| `بيوتيلس_كلي_EX_OK` | `bpyutils.cli.EX_OK` | ثابت |
| `بيوتيلس_كلي_GRAY` | `bpyutils.cli.GRAY` | ثابت |
| `بيوتيلس_كلي_GREEN` | `bpyutils.cli.GREEN` | ثابت |
| `بيوتيلس_كلي_RED` | `bpyutils.cli.RED` | ثابت |
| `بيوتيلس_كلي_وتيل_BOLD` | `bpyutils.cli.util.BOLD` | ثابت |
| `بيوتيلس_كلي_وتيل_CLEAR` | `bpyutils.cli.util.CLEAR` | ثابت |
| `بيوتيلس_كلي_وتيل_CYAN` | `bpyutils.cli.util.CYAN` | ثابت |
| `بيوتيلس_كلي_وتيل_EX_OK` | `bpyutils.cli.util.EX_OK` | ثابت |
| `بيوتيلس_كلي_وتيل_GRAY` | `bpyutils.cli.util.GRAY` | ثابت |
| `بيوتيلس_كلي_وتيل_GREEN` | `bpyutils.cli.util.GREEN` | ثابت |
| `بيوتيلس_كلي_وتيل_RED` | `bpyutils.cli.util.RED` | ثابت |
| `بيوتيلس_كلي_وتيل_ورانج` | `bpyutils.cli.util.ORANGE` | ثابت |
| `بيوتيلس_كلي_وتيل_يلو` | `bpyutils.cli.util.YELLOW` | ثابت |
| `بيوتيلس_كلي_ورانج` | `bpyutils.cli.ORANGE` | ثابت |
| `بيوتيلس_كلي_يلو` | `bpyutils.cli.YELLOW` | ثابت |
| `بيوتيلس_كوماندس_NAME` | `bpyutils.commands.NAME` | ثابت |
| `بيوتيلس_كونست_CPU_COUNT` | `bpyutils.const.CPU_COUNT` | ثابت |
| `بيوتيلس_ليميتس_MAX_ونسيجنيد_SHORT` | `bpyutils.limits.MAX_UNSIGNED_SHORT` | ثابت |
| `بيوتيلس_وتيل_بروكسي_PROXY_كولومنس` | `bpyutils.util.proxy.PROXY_COLUMNS` | ثابت |
| `بيوتيلس_وتيل_جيت_NAME` | `bpyutils.util.git.NAME` | ثابت |
| `بيوتيلس_وتيل_سيستيم_PY2` | `bpyutils.util.system.PY2` | ثابت |
| `بيوتيلس_وتيل_كلي_BOLD` | `bpyutils.util.cli.BOLD` | ثابت |
| `بيوتيلس_وتيل_كلي_CLEAR` | `bpyutils.util.cli.CLEAR` | ثابت |
| `بيوتيلس_وتيل_كلي_CYAN` | `bpyutils.util.cli.CYAN` | ثابت |
| `بيوتيلس_وتيل_كلي_EX_OK` | `bpyutils.util.cli.EX_OK` | ثابت |
| `بيوتيلس_وتيل_كلي_GRAY` | `bpyutils.util.cli.GRAY` | ثابت |
| `بيوتيلس_وتيل_كلي_GREEN` | `bpyutils.util.cli.GREEN` | ثابت |
| `بيوتيلس_وتيل_كلي_RED` | `bpyutils.util.cli.RED` | ثابت |
| `بيوتيلس_وتيل_كلي_ورانج` | `bpyutils.util.cli.ORANGE` | ثابت |
| `بيوتيلس_وتيل_كلي_يلو` | `bpyutils.util.cli.YELLOW` | ثابت |
| `بيوتيلس_وتيل_ينفيرون_بريفيكس` | `bpyutils.util.environ.PREFIX` | ثابت |
