# مكتبة msprime للغة APL

محاكاة الأنساب. كلمات عربية للغة APL تلف حزمة Python الحقيقية `msprime`.

## التثبيت

```
عمار مكتبة تحميل msprime
```

أو من داخل مشروعك:

```apl
استورد msprime
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `msprime`، فلازم تكون متسطبة:

```
pip install msprime
```

## الكلمات اللي بتضيفها

**257 عنصراً عربياً** (الدوال: 239، الثوابت: 18).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `إم_إس_برايم_انسيستري_SMCK` | `msprime.ancestry.SMCK` | دالة |
| `إم_إس_برايم_انسيستري_انسيستري_موديل` | `msprime.ancestry.AncestryModel` | دالة |
| `إم_إس_برايم_انسيستري_انسيستري_موديل_اسديكت` | `msprime.ancestry.AncestryModel.asdict` | دالة |
| `إم_إس_برايم_انسيستري_باراميتريك_انسيستري_موديل` | `msprime.ancestry.ParametricAncestryModel` | دالة |
| `إم_إس_برايم_انسيستري_بيتا_كوليسينت` | `msprime.ancestry.BetaCoalescent` | دالة |
| `إم_إس_برايم_انسيستري_ثابت_بيديجري` | `msprime.ancestry.FixedPedigree` | دالة |
| `إم_إس_برايم_انسيستري_ديراك_كوليسينت` | `msprime.ancestry.DiracCoalescent` | دالة |
| `إم_إس_برايم_انسيستري_ديسكريت_وقت_وريغت_فيشير` | `msprime.ancestry.DiscreteTimeWrightFisher` | دالة |
| `إم_إس_برايم_انسيستري_ستاندارد_كوليسينت` | `msprime.ancestry.StandardCoalescent` | دالة |
| `إم_إس_برايم_انسيستري_سمك_ابروكس_كوليسينت` | `msprime.ancestry.SmcApproxCoalescent` | دالة |
| `إم_إس_برايم_انسيستري_سمك_بريم_ابروكس_كوليسينت` | `msprime.ancestry.SmcPrimeApproxCoalescent` | دالة |
| `إم_إس_برايم_انسيستري_سويب_جينيك_سيليكتيون` | `msprime.ancestry.SweepGenicSelection` | دالة |
| `إم_إس_برايم_انسيستري_سيم_انسيستري` | `msprime.ancestry.sim_ancestry` | دالة |
| `إم_إس_برايم_انسيستري_سيمولات` | `msprime.ancestry.simulate` | دالة |
| `إم_إس_برايم_انسيستري_سيمولاتور` | `msprime.ancestry.Simulator` | دالة |
| `إم_إس_برايم_انسيستري_سيمولاتور_انسخ_تابليس` | `msprime.ancestry.Simulator.copy_tables` | دالة |
| `إم_إس_برايم_انسيستري_سيمولاتور_شغّل` | `msprime.ancestry.Simulator.run` | دالة |
| `إم_إس_برايم_انسيستري_سيمولاتور_شغّل_ريبليكاتيس` | `msprime.ancestry.Simulator.run_replicates` | دالة |
| `إم_إس_برايم_انسيستري_سيمولاتيون_موديل_تشانج` | `msprime.ancestry.SimulationModelChange` | دالة |
| `إم_إس_برايم_انسيستري_سيمولاتيون_موديل_تشانج_اسديكت` | `msprime.ancestry.SimulationModelChange.asdict` | دالة |
| `إم_إس_برايم_انسيستري_عينة` | `msprime.ancestry.Sample` | دالة |
| `إم_إس_برايم_انسيستري_عينة_ضبط` | `msprime.ancestry.SampleSet` | دالة |
| `إم_إس_برايم_انسيستري_عينة_ضبط_اسديكت` | `msprime.ancestry.SampleSet.asdict` | دالة |
| `إم_إس_برايم_انسيستري_نود_نوع` | `msprime.ancestry.NodeType` | دالة |
| `إم_إس_برايم_انسيستري_نود_نوع_اسديكت` | `msprime.ancestry.NodeType.asdict` | دالة |
| `إم_إس_برايم_انسيستري_وقت_ونيتس_ميسماتش_وارنينج` | `msprime.ancestry.TimeUnitsMismatchWarning` | دالة |
| `إم_إس_برايم_انسيستري_يكسيت_ريسون` | `msprime.ancestry.ExitReason` | دالة |
| `إم_إس_برايم_بروفينانك_بارس_بروفينانك` | `msprime.provenance.parse_provenance` | دالة |
| `إم_إس_برايم_بروفينانك_بروفينانك_ينكودير_ديكودير` | `msprime.provenance.ProvenanceEncoderDecoder` | دالة |
| `إم_إس_برايم_بروفينانك_بروفينانك_ينكودير_ديكودير_افتراضي` | `msprime.provenance.ProvenanceEncoderDecoder.default` | دالة |
| `إم_إس_برايم_بروفينانك_بروفينانك_ينكودير_ديكودير_ديكود` | `msprime.provenance.ProvenanceEncoderDecoder.decode` | دالة |
| `إم_إس_برايم_بروفينانك_جسون_ينكود_بروفينانك` | `msprime.provenance.json_encode_provenance` | دالة |
| `إم_إس_برايم_بروفينانك_جلب_بروفينانك_قاموس` | `msprime.provenance.get_provenance_dict` | دالة |
| `إم_إس_برايم_بروفينانك_جلب_ينفيرونمينت` | `msprime.provenance.get_environment` | دالة |
| `إم_إس_برايم_بروفينانك_كورينت_TREE_تسلسل` | `msprime.provenance.CURRENT_TREE_SEQUENCE` | دالة |
| `إم_إس_برايم_بيديجريس_اكتب_بيديجري` | `msprime.pedigrees.write_pedigree` | دالة |
| `إم_إس_برايم_بيديجريس_بارس_بيديجري` | `msprime.pedigrees.parse_pedigree` | دالة |
| `إم_إس_برايم_بيديجريس_بولين_كولومن` | `msprime.pedigrees.BooleanColumn` | دالة |
| `إم_إس_برايم_بيديجريس_بولين_كولومن_بارس_قيمة` | `msprime.pedigrees.BooleanColumn.parse_value` | دالة |
| `إم_إس_برايم_بيديجريس_بيديجري_بويلدير` | `msprime.pedigrees.PedigreeBuilder` | دالة |
| `إم_إس_برايم_بيديجريس_بيديجري_بويلدير_أضف_ينديفيدوال` | `msprime.pedigrees.PedigreeBuilder.add_individual` | دالة |
| `إم_إس_برايم_بيديجريس_بيديجري_بويلدير_أضف_ينديفيدوالس` | `msprime.pedigrees.PedigreeBuilder.add_individuals` | دالة |
| `إم_إس_برايم_بيديجريس_بيديجري_بويلدير_فيناليس` | `msprime.pedigrees.PedigreeBuilder.finalise` | دالة |
| `إم_إس_برايم_بيديجريس_سيم_بيديجري` | `msprime.pedigrees.sim_pedigree` | دالة |
| `إم_إس_برايم_بيديجريس_سيم_بيديجري_باكوارد` | `msprime.pedigrees.sim_pedigree_backward` | دالة |
| `إم_إس_برايم_بيديجريس_سيم_بيديجري_فوروارد` | `msprime.pedigrees.sim_pedigree_forward` | دالة |
| `إم_إس_برايم_بيديجريس_كولومن` | `msprime.pedigrees.Column` | دالة |
| `إم_إس_برايم_بيديجريس_كولومن_بارس_قيمة` | `msprime.pedigrees.Column.parse_value` | دالة |
| `إم_إس_برايم_بيديجريس_نص_ملف_ينديفيدوال` | `msprime.pedigrees.TextFileIndividual` | دالة |
| `إم_إس_برايم_بيديجريس_نص_ور_صحيح_كولومن` | `msprime.pedigrees.StringOrIntColumn` | دالة |
| `إم_إس_برايم_بيديجريس_نص_ور_صحيح_كولومن_بارس_قيمة` | `msprime.pedigrees.StringOrIntColumn.parse_value` | دالة |
| `إم_إس_برايم_بيديجريس_نوميريك_كولومن` | `msprime.pedigrees.NumericColumn` | دالة |
| `إم_إس_برايم_بيديجريس_نوميريك_كولومن_بارس_قيمة` | `msprime.pedigrees.NumericColumn.parse_value` | دالة |
| `إم_إس_برايم_بيديجريس_يد_كولومن` | `msprime.pedigrees.IdColumn` | دالة |
| `إم_إس_برايم_ديموجرافي_ادميكستور` | `msprime.demography.Admixture` | دالة |
| `إم_إس_برايم_ديموجرافي_ادميكستور_جلب_ل_ريبريسينتاتيون` | `msprime.demography.Admixture.get_ll_representation` | دالة |
| `إم_إس_برايم_ديموجرافي_الأقل_حديثاً_ذاكرة_مؤقتة` | `msprime.demography.LruCache` | دالة |
| `إم_إس_برايم_ديموجرافي_باراميتير_تشانج_يفينت` | `msprime.demography.ParameterChangeEvent` | دالة |
| `إم_إس_برايم_ديموجرافي_بوبولاتيون` | `msprime.demography.Population` | دالة |
| `إم_إس_برايم_ديموجرافي_بوبولاتيون_اسديكت` | `msprime.demography.Population.asdict` | دالة |
| `إم_إس_برايم_ديموجرافي_بوبولاتيون_باراميتيرس_تشانج` | `msprime.demography.PopulationParametersChange` | دالة |
| `إم_إس_برايم_ديموجرافي_بوبولاتيون_باراميتيرس_تشانج_جلب_ل_ريبريسينتاتيون` | `msprime.demography.PopulationParametersChange.get_ll_representation` | دالة |
| `إم_إس_برايم_ديموجرافي_بوبولاتيون_حالة` | `msprime.demography.PopulationState` | دالة |
| `إم_إس_برايم_ديموجرافي_بوبولاتيون_حالة_ماتشين` | `msprime.demography.PopulationStateMachine` | دالة |
| `إم_إس_برايم_ديموجرافي_بوبولاتيون_فاليدات` | `msprime.demography.Population.validate` | دالة |
| `إم_إس_برايم_ديموجرافي_بوبولاتيون_قسّم` | `msprime.demography.PopulationSplit` | دالة |
| `إم_إس_برايم_ديموجرافي_بوبولاتيون_قسّم_جلب_ل_ريبريسينتاتيون` | `msprime.demography.PopulationSplit.get_ll_representation` | دالة |
| `إم_إس_برايم_ديموجرافي_بوبولاتيون_كونفيجوراتيون` | `msprime.demography.PopulationConfiguration` | دالة |
| `إم_إس_برايم_ديموجرافي_بوبولاتيون_كونفيجوراتيون_اسديكت` | `msprime.demography.PopulationConfiguration.asdict` | دالة |
| `إم_إس_برايم_ديموجرافي_تشيك_ميجراتيون_معدل` | `msprime.demography.check_migration_rate` | دالة |
| `إم_إس_برايم_ديموجرافي_تشيك_نوم_بوبولاتيونس` | `msprime.demography.check_num_populations` | دالة |
| `إم_إس_برايم_ديموجرافي_حالة_تشانج_يفينت` | `msprime.demography.StateChangeEvent` | دالة |
| `إم_إس_برايم_ديموجرافي_ديموجرافي` | `msprime.demography.Demography` | دالة |
| `إم_إس_برايم_ديموجرافي_ديموجرافي_أدرج_بوبولاتيونس` | `msprime.demography.Demography.insert_populations` | دالة |
| `إم_إس_برايم_ديموجرافي_ديموجرافي_أدرج_يكسترا_بوبولاتيونس` | `msprime.demography.Demography.insert_extra_populations` | دالة |
| `إم_إس_برايم_ديموجرافي_ديموجرافي_أضف_ادميكستور` | `msprime.demography.Demography.add_admixture` | دالة |
| `إم_إس_برايم_ديموجرافي_ديموجرافي_أضف_بوبولاتيون` | `msprime.demography.Demography.add_population` | دالة |
| `إم_إس_برايم_ديموجرافي_ديموجرافي_أضف_بوبولاتيون_باراميتيرس_تشانج` | `msprime.demography.Demography.add_population_parameters_change` | دالة |
| `إم_إس_برايم_ديموجرافي_ديموجرافي_أضف_بوبولاتيون_قسّم` | `msprime.demography.Demography.add_population_split` | دالة |
| `إم_إس_برايم_ديموجرافي_ديموجرافي_أضف_سيمبل_بوتلينيك` | `msprime.demography.Demography.add_simple_bottleneck` | دالة |
| `إم_إس_برايم_ديموجرافي_ديموجرافي_أضف_سينسوس` | `msprime.demography.Demography.add_census` | دالة |
| `إم_إس_برايم_ديموجرافي_ديموجرافي_أضف_ماس_ميجراتيون` | `msprime.demography.Demography.add_mass_migration` | دالة |
| `إم_إس_برايم_ديموجرافي_ديموجرافي_أضف_متماثل_ميجراتيون_معدل_تشانج` | `msprime.demography.Demography.add_symmetric_migration_rate_change` | دالة |
| `إم_إس_برايم_ديموجرافي_ديموجرافي_أضف_ميجراتيون_معدل_تشانج` | `msprime.demography.Demography.add_migration_rate_change` | دالة |
| `إم_إس_برايم_ديموجرافي_ديموجرافي_أضف_يفينت` | `msprime.demography.Demography.add_event` | دالة |
| `إم_إس_برايم_ديموجرافي_ديموجرافي_أضف_ينستانتانياوس_بوتلينيك` | `msprime.demography.Demography.add_instantaneous_bottleneck` | دالة |
| `إم_إس_برايم_ديموجرافي_ديموجرافي_إلى_ديميس` | `msprime.demography.Demography.to_demes` | دالة |
| `إم_إس_برايم_ديموجرافي_ديموجرافي_اسديكت` | `msprime.demography.Demography.asdict` | دالة |
| `إم_إس_برايم_ديموجرافي_ديموجرافي_اسيرت_يكوال` | `msprime.demography.Demography.assert_equal` | دالة |
| `إم_إس_برايم_ديموجرافي_ديموجرافي_اسيرت_يكويفالينت` | `msprime.demography.Demography.assert_equivalent` | دالة |
| `إم_إس_برايم_ديموجرافي_ديموجرافي_انسخ` | `msprime.demography.Demography.copy` | دالة |
| `إم_إس_برايم_ديموجرافي_ديموجرافي_ديبوج` | `msprime.demography.Demography.debug` | دالة |
| `إم_إس_برايم_ديموجرافي_ديموجرافي_ديبوجير` | `msprime.demography.DemographyDebugger` | دالة |
| `إم_إس_برايم_ديموجرافي_ديموجرافي_ديبوجير_برينت_هيستوري` | `msprime.demography.DemographyDebugger.print_history` | دالة |
| `إم_إس_برايم_ديموجرافي_ديموجرافي_ديبوجير_بوبولاتيون_حجم_تراجيكتوري` | `msprime.demography.DemographyDebugger.population_size_trajectory` | دالة |
| `إم_إس_برايم_ديموجرافي_ديموجرافي_ديبوجير_بوسيبل_لينيج_لوكاتيونس` | `msprime.demography.DemographyDebugger.possible_lineage_locations` | دالة |
| `إم_إس_برايم_ديموجرافي_ديموجرافي_ديبوجير_كوليسينك_معدل_تراجيكتوري` | `msprime.demography.DemographyDebugger.coalescence_rate_trajectory` | دالة |
| `إم_إس_برايم_ديموجرافي_ديموجرافي_ديبوجير_لينيج_بروبابيليتيس` | `msprime.demography.DemographyDebugger.lineage_probabilities` | دالة |
| `إم_إس_برايم_ديموجرافي_ديموجرافي_ديبوجير_متوسط_كوليسينك_وقت` | `msprime.demography.DemographyDebugger.mean_coalescence_time` | دالة |
| `إم_إس_برايم_ديموجرافي_ديموجرافي_رتّب_يفينتس` | `msprime.demography.Demography.sort_events` | دالة |
| `إم_إس_برايم_ديموجرافي_ديموجرافي_ستيبينج_ستون_موديل` | `msprime.demography.Demography.stepping_stone_model` | دالة |
| `إم_إس_برايم_ديموجرافي_ديموجرافي_ضبط_متماثل_ميجراتيون_معدل` | `msprime.demography.Demography.set_symmetric_migration_rate` | دالة |
| `إم_إس_برايم_ديموجرافي_ديموجرافي_ضبط_ميجراتيون_معدل` | `msprime.demography.Demography.set_migration_rate` | دالة |
| `إم_إس_برايم_ديموجرافي_ديموجرافي_فاليدات` | `msprime.demography.Demography.validate` | دالة |
| `إم_إس_برايم_ديموجرافي_ديموجرافي_فروم_تري_تسلسل` | `msprime.demography.Demography.from_tree_sequence` | دالة |
| `إم_إس_برايم_ديموجرافي_ديموجرافي_فروم_ديميس` | `msprime.demography.Demography.from_demes` | دالة |
| `إم_إس_برايم_ديموجرافي_ديموجرافي_فروم_سبيسيس_تري` | `msprime.demography.Demography.from_species_tree` | دالة |
| `إم_إس_برايم_ديموجرافي_ديموجرافي_فروم_ستاربيست` | `msprime.demography.Demography.from_starbeast` | دالة |
| `إم_إس_برايم_ديموجرافي_ديموجرافي_فروم_ولد_ستيل` | `msprime.demography.Demography.from_old_style` | دالة |
| `إم_إس_برايم_ديموجرافي_ديموجرافي_يس_يكويفالينت` | `msprime.demography.Demography.is_equivalent` | دالة |
| `إم_إس_برايم_ديموجرافي_ديموجرافي_يسلاند_موديل` | `msprime.demography.Demography.island_model` | دالة |
| `إم_إس_برايم_ديموجرافي_ديموجرافي_يسولاتيد_موديل` | `msprime.demography.Demography.isolated_model` | دالة |
| `إم_إس_برايم_ديموجرافي_ديموجرافيك_يفينت` | `msprime.demography.DemographicEvent` | دالة |
| `إم_إس_برايم_ديموجرافي_ديموجرافيك_يفينت_اسديكت` | `msprime.demography.DemographicEvent.asdict` | دالة |
| `إم_إس_برايم_ديموجرافي_سيمبل_بوتلينيك` | `msprime.demography.SimpleBottleneck` | دالة |
| `إم_إس_برايم_ديموجرافي_سيمبل_بوتلينيك_جلب_ل_ريبريسينتاتيون` | `msprime.demography.SimpleBottleneck.get_ll_representation` | دالة |
| `إم_إس_برايم_ديموجرافي_سينسوس_يفينت` | `msprime.demography.CensusEvent` | دالة |
| `إم_إس_برايم_ديموجرافي_سينسوس_يفينت_جلب_ل_ريبريسينتاتيون` | `msprime.demography.CensusEvent.get_ll_representation` | دالة |
| `إم_إس_برايم_ديموجرافي_فعّل_بوبولاتيون_يفينت` | `msprime.demography.ActivatePopulationEvent` | دالة |
| `إم_إس_برايم_ديموجرافي_فعّل_بوبولاتيون_يفينت_جلب_ل_ريبريسينتاتيون` | `msprime.demography.ActivatePopulationEvent.get_ll_representation` | دالة |
| `إم_إس_برايم_ديموجرافي_لينيج_موفيمينت` | `msprime.demography.LineageMovement` | دالة |
| `إم_إس_برايم_ديموجرافي_لينيج_موفيمينت_يفينت` | `msprime.demography.LineageMovementEvent` | دالة |
| `إم_إس_برايم_ديموجرافي_ماس_ميجراتيون` | `msprime.demography.MassMigration` | دالة |
| `إم_إس_برايم_ديموجرافي_ماس_ميجراتيون_جلب_ل_ريبريسينتاتيون` | `msprime.demography.MassMigration.get_ll_representation` | دالة |
| `إم_إس_برايم_ديموجرافي_متماثل_ميجراتيون_معدل_تشانج` | `msprime.demography.SymmetricMigrationRateChange` | دالة |
| `إم_إس_برايم_ديموجرافي_متماثل_ميجراتيون_معدل_تشانج_جلب_ل_ريبريسينتاتيون` | `msprime.demography.SymmetricMigrationRateChange.get_ll_representation` | دالة |
| `إم_إس_برايم_ديموجرافي_ميجراتيون_معدل_تشانج` | `msprime.demography.MigrationRateChange` | دالة |
| `إم_إس_برايم_ديموجرافي_ميجراتيون_معدل_تشانج_جلب_ل_ريبريسينتاتيون` | `msprime.demography.MigrationRateChange.get_ll_representation` | دالة |
| `إم_إس_برايم_ديموجرافي_يبوتش` | `msprime.demography.Epoch` | دالة |
| `إم_إس_برايم_ديموجرافي_ينستانتانياوس_بوتلينيك` | `msprime.demography.InstantaneousBottleneck` | دالة |
| `إم_إس_برايم_ديموجرافي_ينستانتانياوس_بوتلينيك_جلب_ل_ريبريسينتاتيون` | `msprime.demography.InstantaneousBottleneck.get_ll_representation` | دالة |
| `إم_إس_برايم_ديموجرافي_ينكومبليت_بوبولاتيون_ميتاداتا_وارنينج` | `msprime.demography.IncompletePopulationMetadataWarning` | دالة |
| `إم_إس_برايم_سبيسيس_تريس_بارس_ترانسلات_كوماند` | `msprime.species_trees.parse_translate_command` | دالة |
| `إم_إس_برايم_سبيسيس_تريس_بارس_جروث_معدل` | `msprime.species_trees.parse_growth_rate` | دالة |
| `إم_إس_برايم_سبيسيس_تريس_بارس_رقم_ور_مابينج` | `msprime.species_trees.parse_number_or_mapping` | دالة |
| `إم_إس_برايم_سبيسيس_تريس_بارس_سبيسيس_تري` | `msprime.species_trees.parse_species_tree` | دالة |
| `إم_إس_برايم_سبيسيس_تريس_بارس_ستاربيست` | `msprime.species_trees.parse_starbeast` | دالة |
| `إم_إس_برايم_سبيسيس_تريس_بارس_نيكسوس` | `msprime.species_trees.parse_nexus` | دالة |
| `إم_إس_برايم_سبيسيس_تريس_بارس_نيويك` | `msprime.species_trees.parse_newick` | دالة |
| `إم_إس_برايم_سبيسيس_تريس_بارس_ينيتيال_حجم` | `msprime.species_trees.parse_initial_size` | دالة |
| `إم_إس_برايم_سبيسيس_تريس_بروسيس_ستاربيست_تري` | `msprime.species_trees.process_starbeast_tree` | دالة |
| `إم_إس_برايم_سبيسيس_تريس_تشيك_جينيراتيون_وقت` | `msprime.species_trees.check_generation_time` | دالة |
| `إم_إس_برايم_سبيسيس_تريس_تشيك_نيويك_يمبورت` | `msprime.species_trees.check_newick_import` | دالة |
| `إم_إس_برايم_سبيسيس_تريس_جلب_جينيراتيونس_بير_برانتش_طول_ونيت` | `msprime.species_trees.get_generations_per_branch_length_unit` | دالة |
| `إم_إس_برايم_سبيسيس_تريس_يس_رقم` | `msprime.species_trees.is_number` | دالة |
| `إم_إس_برايم_كلي_أضف_انسيستري_سوبكوماند` | `msprime.cli.add_ancestry_subcommand` | دالة |
| `إم_إس_برايم_كلي_أضف_اوتبوت_ارجومينت` | `msprime.cli.add_output_argument` | دالة |
| `إم_إس_برايم_كلي_أضف_سيمولات_سوبكوماند` | `msprime.cli.add_simulate_subcommand` | دالة |
| `إم_إس_برايم_كلي_أضف_عشوائي_سيد_ارجومينت` | `msprime.cli.add_random_seed_argument` | دالة |
| `إم_إس_برايم_كلي_أضف_عينة_حجم_ارجومينت` | `msprime.cli.add_sample_size_argument` | دالة |
| `إم_إس_برايم_كلي_أضف_موتات_سوبكوماند` | `msprime.cli.add_mutate_subcommand` | دالة |
| `إم_إس_برايم_كلي_إنشاء_سيمولاتيون_رونير` | `msprime.cli.create_simulation_runner` | دالة |
| `إم_إس_برايم_كلي_بارس_عينة_حجم` | `msprime.cli.parse_sample_size` | دالة |
| `إم_إس_برايم_كلي_بارس_عينة_سبيك` | `msprime.cli.parse_sample_spec` | دالة |
| `إم_إس_برايم_كلي_بوسيتيف_صحيح` | `msprime.cli.positive_int` | دالة |
| `إم_إس_برايم_كلي_تشيك_ميجراتيون_معدل` | `msprime.cli.check_migration_rate` | دالة |
| `إم_إس_برايم_كلي_تشيك_يفينت_وقت` | `msprime.cli.check_event_time` | دالة |
| `إم_إس_برايم_كلي_جلب_سينجل_سيد` | `msprime.cli.get_single_seed` | دالة |
| `إم_إس_برايم_كلي_جلب_مسب_بارسير` | `msprime.cli.get_msp_parser` | دالة |
| `إم_إس_برايم_كلي_جلب_مسبمس_بارسير` | `msprime.cli.get_mspms_parser` | دالة |
| `إم_إس_برايم_كلي_جلب_مسبمس_رونير` | `msprime.cli.get_mspms_runner` | دالة |
| `إم_إس_برايم_كلي_جينيرات_سيدس` | `msprime.cli.generate_seeds` | دالة |
| `إم_إس_برايم_كلي_ريس_ادميكستور_ينكومباتابيليتي_خطأ` | `msprime.cli.raise_admixture_incompatability_error` | دالة |
| `إم_إس_برايم_كلي_سيتوب_تسجيل` | `msprime.cli.setup_logging` | دالة |
| `إم_إس_برايم_كلي_سيمولاتيون_رونير` | `msprime.cli.SimulationRunner` | دالة |
| `إم_إس_برايم_كلي_سيمولاتيون_رونير_شغّل` | `msprime.cli.SimulationRunner.run` | دالة |
| `إم_إس_برايم_كلي_شغّل_انسيستري` | `msprime.cli.run_ancestry` | دالة |
| `إم_إس_برايم_كلي_شغّل_سيمولات` | `msprime.cli.run_simulate` | دالة |
| `إم_إس_برايم_كلي_شغّل_موتاتيونس` | `msprime.cli.run_mutations` | دالة |
| `إم_إس_برايم_كلي_ضبط_سيجبيب_هاندلير` | `msprime.cli.set_sigpipe_handler` | دالة |
| `إم_إس_برايم_كلي_كونفيرت_ارج_سطر_إلى_ارجس` | `msprime.cli.convert_arg_line_to_args` | دالة |
| `إم_إس_برايم_كلي_كونفيرت_بوبولاتيون_يد` | `msprime.cli.convert_population_id` | دالة |
| `إم_إس_برايم_كلي_كونفيرت_صحيح` | `msprime.cli.convert_int` | دالة |
| `إم_إس_برايم_كلي_كونفيرت_عشري` | `msprime.cli.convert_float` | دالة |
| `إم_إس_برايم_كلي_كونفيرت_ميجراتيون_ماتريكس` | `msprime.cli.convert_migration_matrix` | دالة |
| `إم_إس_برايم_كلي_ماك_حمّل_ملف_اكتيون` | `msprime.cli.make_load_file_action` | دالة |
| `إم_إس_برايم_كلي_مسب_مين` | `msprime.cli.msp_main` | دالة |
| `إم_إس_برايم_كلي_مسبمس_مين` | `msprime.cli.mspms_main` | دالة |
| `إم_إس_برايم_كلي_هوتسبوتس_إلى_ريكومب_طبّق` | `msprime.cli.hotspots_to_recomb_map` | دالة |
| `إم_إس_برايم_كلي_ينديكسيد_اكتيون` | `msprime.cli.IndexedAction` | دالة |
| `إم_إس_برايم_كور_امسح_سيد_رنج` | `msprime.core.clear_seed_rng` | دالة |
| `إم_إس_برايم_كور_تابل_ينتري` | `msprime.core.TableEntry` | دالة |
| `إم_إس_برايم_كور_تابل_ينتري_اس_نص` | `msprime.core.TableEntry.as_text` | دالة |
| `إم_إس_برايم_كور_تابل_ينتري_اس_هتمل` | `msprime.core.TableEntry.as_html` | دالة |
| `إم_إس_برايم_كور_جلب_سيد_رنج` | `msprime.core.get_seed_rng` | دالة |
| `إم_إس_برايم_كور_جلب_عشوائي_سيد` | `msprime.core.get_random_seed` | دالة |
| `إم_إس_برايم_كور_ضبط_سيد_رنج_سيد` | `msprime.core.set_seed_rng_seed` | دالة |
| `إم_إس_برايم_كور_نص_تابل` | `msprime.core.text_table` | دالة |
| `إم_إس_برايم_كور_هتمل_تابل` | `msprime.core.html_table` | دالة |
| `إم_إس_برايم_كور_يسينتيجير` | `msprime.core.isinteger` | دالة |
| `إم_إس_برايم_ليكيليهود_سجل_ارج_ليكيليهود` | `msprime.likelihood.log_arg_likelihood` | دالة |
| `إم_إس_برايم_ليكيليهود_سجل_موتاتيون_ليكيليهود` | `msprime.likelihood.log_mutation_likelihood` | دالة |
| `إم_إس_برايم_موتاتيونس_EL2` | `msprime.mutations.EL2` | دالة |
| `إم_إس_برايم_موتاتيونس_F84` | `msprime.mutations.F84` | دالة |
| `إم_إس_برايم_موتاتيونس_GTR` | `msprime.mutations.GTR` | دالة |
| `إم_إس_برايم_موتاتيونس_HKY` | `msprime.mutations.HKY` | دالة |
| `إم_إس_برايم_موتاتيونس_JC69` | `msprime.mutations.JC69` | دالة |
| `إم_إس_برايم_موتاتيونس_PAM` | `msprime.mutations.PAM` | دالة |
| `إم_إس_برايم_موتاتيونس_SMM` | `msprime.mutations.SMM` | دالة |
| `إم_إس_برايم_موتاتيونس_S_لي_M_موتاتيون_موديل` | `msprime.mutations.SLiMMutationModel` | دالة |
| `إم_إس_برايم_موتاتيونس_S_لي_مف_6_موتاتيون_موديل` | `msprime.mutations.SLiMv6MutationModel` | دالة |
| `إم_إس_برايم_موتاتيونس_TPM` | `msprime.mutations.TPM` | دالة |
| `إم_إس_برايم_موتاتيونس_بلوسوم62` | `msprime.mutations.BLOSUM62` | دالة |
| `إم_إس_برايم_موتاتيونس_بيناري_موتاتيون_موديل` | `msprime.mutations.BinaryMutationModel` | دالة |
| `إم_إس_برايم_موتاتيونس_جينيرال_ميكروسات_معدل_ماتريكس` | `msprime.mutations.general_microsat_rate_matrix` | دالة |
| `إم_إس_برايم_موتاتيونس_سيم_موتاتيونس` | `msprime.mutations.sim_mutations` | دالة |
| `إم_إس_برايم_موتاتيونس_ماتريكس_موتاتيون_موديل` | `msprime.mutations.MatrixMutationModel` | دالة |
| `إم_إس_برايم_موتاتيونس_موتات` | `msprime.mutations.mutate` | دالة |
| `إم_إس_برايم_موتاتيونس_موتاتيون_موديل` | `msprime.mutations.MutationModel` | دالة |
| `إم_إس_برايم_موتاتيونس_موتاتيون_موديل_اسديكت` | `msprime.mutations.MutationModel.asdict` | دالة |
| `إم_إس_برايم_موتاتيونس_موتاتيون_موديل_فاكتوري` | `msprime.mutations.mutation_model_factory` | دالة |
| `إم_إس_برايم_موتاتيونس_ميكروسات_موتاتيون_موديل` | `msprime.mutations.MicrosatMutationModel` | دالة |
| `إم_إس_برايم_موتاتيونس_ينفينيت_اليليس` | `msprime.mutations.InfiniteAlleles` | دالة |
| `إم_إس_برايم_موتاتيونس_ينفينيت_سيتيس` | `msprime.mutations.InfiniteSites` | دالة |
| `إم_إس_برايم_ينتيرفالس_ريكومبيناتيون_طبّق` | `msprime.intervals.RecombinationMap` | دالة |
| `إم_إس_برايم_ينتيرفالس_ريكومبيناتيون_طبّق_اسديكت` | `msprime.intervals.RecombinationMap.asdict` | دالة |
| `إم_إس_برايم_ينتيرفالس_ريكومبيناتيون_طبّق_اقرأ_هابماب` | `msprime.intervals.RecombinationMap.read_hapmap` | دالة |
| `إم_إس_برايم_ينتيرفالس_ريكومبيناتيون_طبّق_جلب_إجمالي_ريكومبيناتيون_معدل` | `msprime.intervals.RecombinationMap.get_total_recombination_rate` | دالة |
| `إم_إس_برايم_ينتيرفالس_ريكومبيناتيون_طبّق_جلب_بوسيتيونس` | `msprime.intervals.RecombinationMap.get_positions` | دالة |
| `إم_إس_برايم_ينتيرفالس_ريكومبيناتيون_طبّق_جلب_بير_لوكوس_ريكومبيناتيون_معدل` | `msprime.intervals.RecombinationMap.get_per_locus_recombination_rate` | دالة |
| `إم_إس_برايم_ينتيرفالس_ريكومبيناتيون_طبّق_جلب_تسلسل_طول` | `msprime.intervals.RecombinationMap.get_sequence_length` | دالة |
| `إم_إس_برايم_ينتيرفالس_ريكومبيناتيون_طبّق_جلب_حجم` | `msprime.intervals.RecombinationMap.get_size` | دالة |
| `إم_إس_برايم_ينتيرفالس_ريكومبيناتيون_طبّق_جلب_راتيس` | `msprime.intervals.RecombinationMap.get_rates` | دالة |
| `إم_إس_برايم_ينتيرفالس_ريكومبيناتيون_طبّق_جلب_طول` | `msprime.intervals.RecombinationMap.get_length` | دالة |
| `إم_إس_برايم_ينتيرفالس_ريكومبيناتيون_طبّق_جلب_نوم_لوسي` | `msprime.intervals.RecombinationMap.get_num_loci` | دالة |
| `إم_إس_برايم_ينتيرفالس_ريكومبيناتيون_طبّق_جينيتيك_إلى_فيسيكال` | `msprime.intervals.RecombinationMap.genetic_to_physical` | دالة |
| `إم_إس_برايم_ينتيرفالس_ريكومبيناتيون_طبّق_فيسيكال_إلى_جينيتيك` | `msprime.intervals.RecombinationMap.physical_to_genetic` | دالة |
| `إم_إس_برايم_ينتيرفالس_ريكومبيناتيون_طبّق_فيسيكال_إلى_ديسكريت_جينيتيك` | `msprime.intervals.RecombinationMap.physical_to_discrete_genetic` | دالة |
| `إم_إس_برايم_ينتيرفالس_ريكومبيناتيون_طبّق_ونيفورم_طبّق` | `msprime.intervals.RecombinationMap.uniform_map` | دالة |
| `إم_إس_برايم_ينتيرفالس_معدل_طبّق` | `msprime.intervals.RateMap` | دالة |
| `إم_إس_برايم_ينتيرفالس_معدل_طبّق_اسديكت` | `msprime.intervals.RateMap.asdict` | دالة |
| `إم_إس_برايم_ينتيرفالس_معدل_طبّق_اقرأ_هابماب` | `msprime.intervals.RateMap.read_hapmap` | دالة |
| `إم_إس_برايم_ينتيرفالس_معدل_طبّق_انسخ` | `msprime.intervals.RateMap.copy` | دالة |
| `إم_إس_برايم_ينتيرفالس_معدل_طبّق_جد_فهرس` | `msprime.intervals.RateMap.find_index` | دالة |
| `إم_إس_برايم_ينتيرفالس_معدل_طبّق_جلب_كومولاتيف_ماس` | `msprime.intervals.RateMap.get_cumulative_mass` | دالة |
| `إم_إس_برايم_ينتيرفالس_معدل_طبّق_جلب_معدل` | `msprime.intervals.RateMap.get_rate` | دالة |
| `إم_إس_برايم_ينتيرفالس_معدل_طبّق_شريحة` | `msprime.intervals.RateMap.slice` | دالة |
| `إم_إس_برايم_ينتيرفالس_معدل_طبّق_ميسينج_ينتيرفالس` | `msprime.intervals.RateMap.missing_intervals` | دالة |
| `إم_إس_برايم_ينتيرفالس_معدل_طبّق_ونيفورم` | `msprime.intervals.RateMap.uniform` | دالة |
| `إم_إس_برايم_NODE_IS_CA_EVENT` | `msprime.NODE_IS_CA_EVENT` | ثابت |
| `إم_إس_برايم_NODE_IS_CEN_EVENT` | `msprime.NODE_IS_CEN_EVENT` | ثابت |
| `إم_إس_برايم_NODE_IS_GC_EVENT` | `msprime.NODE_IS_GC_EVENT` | ثابت |
| `إم_إس_برايم_NODE_IS_MIG_EVENT` | `msprime.NODE_IS_MIG_EVENT` | ثابت |
| `إم_إس_برايم_NODE_IS_PASS_ثراوغ` | `msprime.NODE_IS_PASS_THROUGH` | ثابت |
| `إم_إس_برايم_NODE_IS_RE_EVENT` | `msprime.NODE_IS_RE_EVENT` | ثابت |
| `إم_إس_برايم_انسيستري_TIME_UNITS_جينيراتيونس` | `msprime.ancestry.TIME_UNITS_GENERATIONS` | ثابت |
| `إم_إس_برايم_انسيستري_يكسيت_ريسون_MAX_TIME` | `msprime.ancestry.ExitReason.MAX_TIME` | ثابت |
| `إم_إس_برايم_انسيستري_يكسيت_ريسون_MAX_يفينتس` | `msprime.ancestry.ExitReason.MAX_EVENTS` | ثابت |
| `إم_إس_برايم_انسيستري_يكسيت_ريسون_MODEL_كومبليت` | `msprime.ancestry.ExitReason.MODEL_COMPLETE` | ثابت |
| `إم_إس_برايم_انسيستري_يكسيت_ريسون_كوليسينك` | `msprime.ancestry.ExitReason.COALESCENCE` | ثابت |
| `إم_إس_برايم_بيناري` | `msprime.BINARY` | ثابت |
| `إم_إس_برايم_ديموجرافي_بوبولاتيون_حالة_ماتشين_اكتيف` | `msprime.demography.PopulationStateMachine.ACTIVE` | ثابت |
| `إم_إس_برايم_ديموجرافي_بوبولاتيون_حالة_ماتشين_بريفياوسلي_اكتيف` | `msprime.demography.PopulationStateMachine.PREVIOUSLY_ACTIVE` | ثابت |
| `إم_إس_برايم_ديموجرافي_بوبولاتيون_حالة_ماتشين_يناكتيف` | `msprime.demography.PopulationStateMachine.INACTIVE` | ثابت |
| `إم_إس_برايم_موتاتيونس_بيناري` | `msprime.mutations.BINARY` | ثابت |
| `إم_إس_برايم_موتاتيونس_نوكليوتيديس` | `msprime.mutations.NUCLEOTIDES` | ثابت |
| `إم_إس_برايم_نوكليوتيديس` | `msprime.NUCLEOTIDES` | ثابت |
