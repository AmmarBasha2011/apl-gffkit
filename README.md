# مكتبة gffkit للغة APL

مكتبة gffkit للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `gffkit`.

## التثبيت

```
عمار مكتبة تحميل gffkit
```

أو من داخل مشروعك:

```apl
استورد gffkit
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `gffkit`، فلازم تكون متسطبة:

```
pip install gffkit
```

## الكلمات اللي بتضيفها

**205 عنصراً عربياً** (الدوال: 203، الثوابت: 2).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `جفكيت_أضف_وتر_أدرج_وترس_بعد_ماتشينج_يكسونس` | `gffkit.add_utr.insert_utrs_after_matching_exons` | دالة |
| `جفكيت_أضف_وتر_أضف_وترس_ليك_اجات` | `gffkit.add_utr.add_utrs_like_agat` | دالة |
| `جفكيت_أضف_وتر_افتح_نص` | `gffkit.add_utr.open_text` | دالة |
| `جفكيت_أضف_وتر_اقرأ_جف` | `gffkit.add_utr.read_gff` | دالة |
| `جفكيت_أضف_وتر_اكتب_جف_3` | `gffkit.add_utr.write_gff3` | دالة |
| `جفكيت_أضف_وتر_بارس_اترس` | `gffkit.add_utr.parse_attrs` | دالة |
| `جفكيت_أضف_وتر_بويلد_بارسير` | `gffkit.add_utr.build_parser` | دالة |
| `جفكيت_أضف_وتر_بويلد_وسيد_يدس` | `gffkit.add_utr.build_used_ids` | دالة |
| `جفكيت_أضف_وتر_سوبتراكت_ينتيرفالس` | `gffkit.add_utr.subtract_intervals` | دالة |
| `جفكيت_أضف_وتر_فريد_يد` | `gffkit.add_utr.unique_id` | دالة |
| `جفكيت_أضف_وتر_فورمات_جف_3_اترس` | `gffkit.add_utr.format_gff3_attrs` | دالة |
| `جفكيت_أضف_وتر_فيتور` | `gffkit.add_utr.Feature` | دالة |
| `جفكيت_أضف_وتر_فيتور_إلى_جف_3` | `gffkit.add_utr.Feature.to_gff3` | دالة |
| `جفكيت_أضف_وتر_فيتور_بارينت_يدس` | `gffkit.add_utr.Feature.parent_ids` | دالة |
| `جفكيت_أضف_وتر_فيتور_جلب_يد` | `gffkit.add_utr.Feature.get_id` | دالة |
| `جفكيت_أضف_وتر_كلاسيفي_وتر` | `gffkit.add_utr.classify_utr` | دالة |
| `جفكيت_أضف_وتر_ماك_وتر_فيتور` | `gffkit.add_utr.make_utr_feature` | دالة |
| `جفكيت_أضف_وتر_ميرج_ينتيرفالس` | `gffkit.add_utr.merge_intervals` | دالة |
| `جفكيت_أضف_وتر_مين` | `gffkit.add_utr.main` | دالة |
| `جفكيت_أضف_وتر_هل_وتر_نوع` | `gffkit.add_utr.is_utr_type` | دالة |
| `جفكيت_جفستات_اكتب_تابل` | `gffkit.gffstat.write_table` | دالة |
| `جفكيت_جفستات_بارس_اتريبوتيس` | `gffkit.gffstat.parse_attributes` | دالة |
| `جفكيت_جفستات_بارس_ارجس` | `gffkit.gffstat.parse_args` | دالة |
| `جفكيت_جفستات_ترانسكريبت_موديل` | `gffkit.gffstat.TranscriptModel` | دالة |
| `جفكيت_جفستات_سبيسيس_اسم` | `gffkit.gffstat.species_name` | دالة |
| `جفكيت_جفستات_قسّم_بارينتس` | `gffkit.gffstat.split_parents` | دالة |
| `جفكيت_جفستات_كالكولات_إحصاءات` | `gffkit.gffstat.calculate_statistics` | دالة |
| `جفكيت_جفستات_كوليكت_جف_فيليس` | `gffkit.gffstat.collect_gff_files` | دالة |
| `جفكيت_جفستات_متوسط` | `gffkit.gffstat.mean` | دالة |
| `جفكيت_جفستات_مين` | `gffkit.gffstat.main` | دالة |
| `جفكيت_جلب_الأطول_ترانسكريبت_افتح_نص` | `gffkit.get_longest_transcript.open_text` | دالة |
| `جفكيت_جلب_الأطول_ترانسكريبت_اكتب_سيليكتيد_فيتوريس` | `gffkit.get_longest_transcript.write_selected_features` | دالة |
| `جفكيت_جلب_الأطول_ترانسكريبت_اوتبوت_اسم` | `gffkit.get_longest_transcript.output_name` | دالة |
| `جفكيت_جلب_الأطول_ترانسكريبت_بارس_اتريبوتيس` | `gffkit.get_longest_transcript.parse_attributes` | دالة |
| `جفكيت_جلب_الأطول_ترانسكريبت_بارس_ارجس` | `gffkit.get_longest_transcript.parse_args` | دالة |
| `جفكيت_جلب_الأطول_ترانسكريبت_بارس_فيتور_سطر` | `gffkit.get_longest_transcript.parse_feature_line` | دالة |
| `جفكيت_جلب_الأطول_ترانسكريبت_ترانسكريبت` | `gffkit.get_longest_transcript.Transcript` | دالة |
| `جفكيت_جلب_الأطول_ترانسكريبت_جد_الأطول_ترانسكريبتس` | `gffkit.get_longest_transcript.find_longest_transcripts` | دالة |
| `جفكيت_جلب_الأطول_ترانسكريبت_ريبلاك_بارينت_اتريبوت` | `gffkit.get_longest_transcript.replace_parent_attribute` | دالة |
| `جفكيت_جلب_الأطول_ترانسكريبت_قسّم_بارينتس` | `gffkit.get_longest_transcript.split_parents` | دالة |
| `جفكيت_جلب_الأطول_ترانسكريبت_كوليكت_ينبوت_فيليس` | `gffkit.get_longest_transcript.collect_input_files` | دالة |
| `جفكيت_جلب_الأطول_ترانسكريبت_مين` | `gffkit.get_longest_transcript.main` | دالة |
| `جفكيت_جلب_الأطول_ترانسكريبت_هل_ينبوت_جف` | `gffkit.get_longest_transcript.is_input_gff` | دالة |
| `جفكيت_ديتيكت_بريدج_ميرجيد_جينيس_اتحاد_جد_كلوستير` | `gffkit.detect_bridge_merged_genes.union_find_cluster` | دالة |
| `جفكيت_ديتيكت_بريدج_ميرجيد_جينيس_اقرأ_جف_3` | `gffkit.detect_bridge_merged_genes.read_gff3` | دالة |
| `جفكيت_ديتيكت_بريدج_ميرجيد_جينيس_اناليز_جين` | `gffkit.detect_bridge_merged_genes.analyze_gene` | دالة |
| `جفكيت_ديتيكت_بريدج_ميرجيد_جينيس_اناليز_جين_اوتو` | `gffkit.detect_bridge_merged_genes.analyze_gene_auto` | دالة |
| `جفكيت_ديتيكت_بريدج_ميرجيد_جينيس_اناليز_جين_تاسك` | `gffkit.detect_bridge_merged_genes.analyze_gene_task` | دالة |
| `جفكيت_ديتيكت_بريدج_ميرجيد_جينيس_اوتو_ثريشولد_مدى` | `gffkit.detect_bridge_merged_genes.auto_threshold_range` | دالة |
| `جفكيت_ديتيكت_بريدج_ميرجيد_جينيس_بارس_اتريبوتيس` | `gffkit.detect_bridge_merged_genes.parse_attributes` | دالة |
| `جفكيت_ديتيكت_بريدج_ميرجيد_جينيس_بلوكس_إلى_جراوبس` | `gffkit.detect_bridge_merged_genes.blocks_to_groups` | دالة |
| `جفكيت_ديتيكت_بريدج_ميرجيد_جينيس_ترانسكريبت` | `gffkit.detect_bridge_merged_genes.Transcript` | دالة |
| `جفكيت_ديتيكت_بريدج_ميرجيد_جينيس_ترانسكريبت_جلب_بلوكس` | `gffkit.detect_bridge_merged_genes.Transcript.get_blocks` | دالة |
| `جفكيت_ديتيكت_بريدج_ميرجيد_جينيس_ترانسكريبت_سبان` | `gffkit.detect_bridge_merged_genes.Transcript.span` | دالة |
| `جفكيت_ديتيكت_بريدج_ميرجيد_جينيس_ترانسكريبت_هل_بريدج_كانديدات` | `gffkit.detect_bridge_merged_genes.transcript_is_bridge_candidate` | دالة |
| `جفكيت_ديتيكت_بريدج_ميرجيد_جينيس_ترانسكريبت_هيتس_كلوستيرس` | `gffkit.detect_bridge_merged_genes.transcript_hits_clusters` | دالة |
| `جفكيت_ديتيكت_بريدج_ميرجيد_جينيس_ترانسكريبت_وبسيرفيد_بلوكس` | `gffkit.detect_bridge_merged_genes.Transcript.observed_blocks` | دالة |
| `جفكيت_ديتيكت_بريدج_ميرجيد_جينيس_ترانسكريبت_ينترونس` | `gffkit.detect_bridge_merged_genes.Transcript.introns` | دالة |
| `جفكيت_ديتيكت_بريدج_ميرجيد_جينيس_جين` | `gffkit.detect_bridge_merged_genes.Gene` | دالة |
| `جفكيت_ديتيكت_بريدج_ميرجيد_جينيس_كريتيكال_ثريشولدس` | `gffkit.detect_bridge_merged_genes.critical_thresholds` | دالة |
| `جفكيت_ديتيكت_بريدج_ميرجيد_جينيس_كلوستير_مدى` | `gffkit.detect_bridge_merged_genes.cluster_range` | دالة |
| `جفكيت_ديتيكت_بريدج_ميرجيد_جينيس_كوليكت_فريد_ينترونس` | `gffkit.detect_bridge_merged_genes.collect_unique_introns` | دالة |
| `جفكيت_ديتيكت_بريدج_ميرجيد_جينيس_لينير_كوانتيل` | `gffkit.detect_bridge_merged_genes.linear_quantile` | دالة |
| `جفكيت_ديتيكت_بريدج_ميرجيد_جينيس_ميرج_ينتيرفالس` | `gffkit.detect_bridge_merged_genes.merge_intervals` | دالة |
| `جفكيت_ديتيكت_بريدج_ميرجيد_جينيس_مين` | `gffkit.detect_bridge_merged_genes.main` | دالة |
| `جفكيت_ديتيكت_بريدج_ميرجيد_جينيس_ينتيرفال_جاب` | `gffkit.detect_bridge_merged_genes.interval_gap` | دالة |
| `جفكيت_ديتيكت_بريدج_ميرجيد_جينيس_ينتيرفال_وفيرلاب` | `gffkit.detect_bridge_merged_genes.interval_overlap` | دالة |
| `جفكيت_ديتيكت_بريدج_ميرجيد_جينيس_ينتيرفال_وفيرلاب_ور_أغلق` | `gffkit.detect_bridge_merged_genes.interval_overlap_or_close` | دالة |
| `جفكيت_ريبير_وفيرسبليت_جينيس_ابلي_ريبيرس` | `gffkit.repair_oversplit_genes.apply_repairs` | دالة |
| `جفكيت_ريبير_وفيرسبليت_جينيس_بويلد_ارج_بارسير` | `gffkit.repair_oversplit_genes.build_arg_parser` | دالة |
| `جفكيت_ريبير_وفيرسبليت_جينيس_بويلد_كانديداتيس` | `gffkit.repair_oversplit_genes.build_candidates` | دالة |
| `جفكيت_ريبير_وفيرسبليت_جينيس_جد_ادجاسينت_أزواج` | `gffkit.repair_oversplit_genes.find_adjacent_pairs` | دالة |
| `جفكيت_ريبير_وفيرسبليت_جينيس_ريبير_وفير_قسّم_جينيس` | `gffkit.repair_oversplit_genes.repair_over_split_genes` | دالة |
| `جفكيت_ريبير_وفيرسبليت_جينيس_زوج_سبيك` | `gffkit.repair_oversplit_genes.PairSpec` | دالة |
| `جفكيت_ريبير_وفيرسبليت_جينيس_سكان_بامس` | `gffkit.repair_oversplit_genes.scan_bams` | دالة |
| `جفكيت_ريبير_وفيرسبليت_جينيس_مين` | `gffkit.repair_oversplit_genes.main` | دالة |
| `جفكيت_رينام_رتّب_جف_3_افتح_نص` | `gffkit.rename_sort_gff3.open_text` | دالة |
| `جفكيت_رينام_رتّب_جف_3_اقرأ_جف` | `gffkit.rename_sort_gff3.read_gff` | دالة |
| `جفكيت_رينام_رتّب_جف_3_اكتب_يد_طبّق` | `gffkit.rename_sort_gff3.write_id_map` | دالة |
| `جفكيت_رينام_رتّب_جف_3_بارس_اترس` | `gffkit.rename_sort_gff3.parse_attrs` | دالة |
| `جفكيت_رينام_رتّب_جف_3_تشر_كود` | `gffkit.rename_sort_gff3.chr_code` | دالة |
| `جفكيت_رينام_رتّب_جف_3_تشر_مفتاح` | `gffkit.rename_sort_gff3.chr_key` | دالة |
| `جفكيت_رينام_رتّب_جف_3_حدّث_بارينت_اتر` | `gffkit.rename_sort_gff3.update_parent_attr` | دالة |
| `جفكيت_رينام_رتّب_جف_3_حدّث_يد_اتر` | `gffkit.rename_sort_gff3.update_id_attr` | دالة |
| `جفكيت_رينام_رتّب_جف_3_صفّي_تشروموسوم_فيتوريس` | `gffkit.rename_sort_gff3.filter_chromosome_features` | دالة |
| `جفكيت_رينام_رتّب_جف_3_فورمات_اترس` | `gffkit.rename_sort_gff3.format_attrs` | دالة |
| `جفكيت_رينام_رتّب_جف_3_فيتور` | `gffkit.rename_sort_gff3.Feature` | دالة |
| `جفكيت_رينام_رتّب_جف_3_فيتور_إلى_سطر` | `gffkit.rename_sort_gff3.Feature.to_line` | دالة |
| `جفكيت_رينام_رتّب_جف_3_فيتور_بارينتس` | `gffkit.rename_sort_gff3.Feature.parents` | دالة |
| `جفكيت_رينام_رتّب_جف_3_فيتور_رتّب_مفتاح` | `gffkit.rename_sort_gff3.feature_sort_key` | دالة |
| `جفكيت_رينام_رتّب_جف_3_فيتور_يد` | `gffkit.rename_sort_gff3.Feature.id` | دالة |
| `جفكيت_رينام_رتّب_جف_3_مين` | `gffkit.rename_sort_gff3.main` | دالة |
| `جفكيت_رينام_رتّب_جف_3_هل_ترانسكريبت_نوع` | `gffkit.rename_sort_gff3.is_transcript_type` | دالة |
| `جفكيت_رينام_رتّب_جف_3_هل_تشروموسوم_سيقيد` | `gffkit.rename_sort_gff3.is_chromosome_seqid` | دالة |
| `جفكيت_كومبليمينت_انوتاتيونس_أي_فيتور_وفيرلاب` | `gffkit.complement_annotations.any_feature_overlap` | دالة |
| `جفكيت_كومبليمينت_انوتاتيونس_انوتاتيون_ضبط` | `gffkit.complement_annotations.AnnotationSet` | دالة |
| `جفكيت_كومبليمينت_انوتاتيونس_انوتاتيون_ضبط_اكتب_جف_3` | `gffkit.complement_annotations.AnnotationSet.write_gff3` | دالة |
| `جفكيت_كومبليمينت_انوتاتيونس_انوتاتيون_ضبط_كل_ناميس` | `gffkit.complement_annotations.AnnotationSet.all_names` | دالة |
| `جفكيت_كومبليمينت_انوتاتيونس_انوتاتيون_ضبط_كل_يدس` | `gffkit.complement_annotations.AnnotationSet.all_ids` | دالة |
| `جفكيت_كومبليمينت_انوتاتيونس_انوتاتيون_ضبط_ليفيل_كاونتس` | `gffkit.complement_annotations.AnnotationSet.level_counts` | دالة |
| `جفكيت_كومبليمينت_انوتاتيونس_انوتاتيون_ضبط_معلومات` | `gffkit.complement_annotations.AnnotationSet.info` | دالة |
| `جفكيت_كومبليمينت_انوتاتيونس_بارس_انوتاتيون_ملف` | `gffkit.complement_annotations.parse_annotation_file` | دالة |
| `جفكيت_كومبليمينت_انوتاتيونس_بارس_جتف` | `gffkit.complement_annotations.parse_gtf` | دالة |
| `جفكيت_كومبليمينت_انوتاتيونس_بارس_جتف_اتريبوتيس` | `gffkit.complement_annotations.parse_gtf_attributes` | دالة |
| `جفكيت_كومبليمينت_انوتاتيونس_بارس_جف_3` | `gffkit.complement_annotations.parse_gff3` | دالة |
| `جفكيت_كومبليمينت_انوتاتيونس_بارس_جف_3_اتريبوتيس` | `gffkit.complement_annotations.parse_gff3_attributes` | دالة |
| `جفكيت_كومبليمينت_انوتاتيونس_بارس_سواب_ريجيونس` | `gffkit.complement_annotations.parse_swap_regions` | دالة |
| `جفكيت_كومبليمينت_انوتاتيونس_بارس_سواب_ريجيونس_فروم_تسف` | `gffkit.complement_annotations.parse_swap_regions_from_tsv` | دالة |
| `جفكيت_كومبليمينت_انوتاتيونس_بارس_ينبوت_فيليس` | `gffkit.complement_annotations.parse_input_files` | دالة |
| `جفكيت_كومبليمينت_انوتاتيونس_برينت_كومبليمينت_ريسوم` | `gffkit.complement_annotations.print_complement_resume` | دالة |
| `جفكيت_كومبليمينت_انوتاتيونس_بويلد_ارج_بارسير` | `gffkit.complement_annotations.build_arg_parser` | دالة |
| `جفكيت_كومبليمينت_انوتاتيونس_بويلد_بريوريتي_سيتس_فور_ريجيون_سواب` | `gffkit.complement_annotations.build_priority_sets_for_region_swap` | دالة |
| `جفكيت_كومبليمينت_انوتاتيونس_جلب_كدس_فيتوريس` | `gffkit.complement_annotations.get_cds_features` | دالة |
| `جفكيت_كومبليمينت_انوتاتيونس_جلب_ل_3_فيتوريس` | `gffkit.complement_annotations.get_l3_features` | دالة |
| `جفكيت_كومبليمينت_انوتاتيونس_جين_يملك_كدس` | `gffkit.complement_annotations.gene_has_cds` | دالة |
| `جفكيت_كومبليمينت_انوتاتيونس_حدّث_وفيرلابينج_ساورسيس` | `gffkit.complement_annotations.update_overlapping_sources` | دالة |
| `جفكيت_كومبليمينت_انوتاتيونس_ديتيكت_فورمات` | `gffkit.complement_annotations.detect_format` | دالة |
| `جفكيت_كومبليمينت_انوتاتيونس_روت_ينتيرفال_فهرس` | `gffkit.complement_annotations.RootIntervalIndex` | دالة |
| `جفكيت_كومبليمينت_انوتاتيونس_روت_ينتيرفال_فهرس_أضف` | `gffkit.complement_annotations.RootIntervalIndex.add` | دالة |
| `جفكيت_كومبليمينت_انوتاتيونس_روت_ينتيرفال_فهرس_وفيرلابينج` | `gffkit.complement_annotations.RootIntervalIndex.overlapping` | دالة |
| `جفكيت_كومبليمينت_انوتاتيونس_ريفيرينك_فيتور_هل_سواب_تارجيت` | `gffkit.complement_annotations.reference_feature_is_swap_target` | دالة |
| `جفكيت_كومبليمينت_انوتاتيونس_ستراند_كومباتيبل` | `gffkit.complement_annotations.strand_compatible` | دالة |
| `جفكيت_كومبليمينت_انوتاتيونس_سواب_ريجيون` | `gffkit.complement_annotations.SwapRegion` | دالة |
| `جفكيت_كومبليمينت_انوتاتيونس_شاولد_أضف_روت` | `gffkit.complement_annotations.should_add_root` | دالة |
| `جفكيت_كومبليمينت_انوتاتيونس_ضبط_تري_ساورك` | `gffkit.complement_annotations.set_tree_source` | دالة |
| `جفكيت_كومبليمينت_انوتاتيونس_فيتور` | `gffkit.complement_annotations.Feature` | دالة |
| `جفكيت_كومبليمينت_انوتاتيونس_فيتور_أضف_تشيلد` | `gffkit.complement_annotations.Feature.add_child` | دالة |
| `جفكيت_كومبليمينت_انوتاتيونس_فيتور_إلى_جف_3_أسطر` | `gffkit.complement_annotations.Feature.to_gff3_lines` | دالة |
| `جفكيت_كومبليمينت_انوتاتيونس_فيتور_تكرار_ديسيندانتس` | `gffkit.complement_annotations.Feature.iter_descendants` | دالة |
| `جفكيت_كومبليمينت_انوتاتيونس_فيتور_تكرار_كل` | `gffkit.complement_annotations.Feature.iter_all` | دالة |
| `جفكيت_كومبليمينت_انوتاتيونس_فيتور_ديب_كلون` | `gffkit.complement_annotations.Feature.deep_clone` | دالة |
| `جفكيت_كومبليمينت_انوتاتيونس_فيتور_وفيرلابس` | `gffkit.complement_annotations.Feature.overlaps` | دالة |
| `جفكيت_كومبليمينت_انوتاتيونس_فيتور_وفيرلابس_ريجيون` | `gffkit.complement_annotations.feature_overlaps_region` | دالة |
| `جفكيت_كومبليمينت_انوتاتيونس_فيتور_ين_سواب_ريجيونس` | `gffkit.complement_annotations.feature_in_swap_regions` | دالة |
| `جفكيت_كومبليمينت_انوتاتيونس_قسّم_ساورك_ناميس` | `gffkit.complement_annotations.split_source_names` | دالة |
| `جفكيت_كومبليمينت_انوتاتيونس_كدس_حجم_نت` | `gffkit.complement_annotations.cds_size_nt` | دالة |
| `جفكيت_كومبليمينت_انوتاتيونس_كوليكت_ساورك_ناميس` | `gffkit.complement_annotations.collect_source_names` | دالة |
| `جفكيت_كومبليمينت_انوتاتيونس_كومبليمينت_انوتاتيونس` | `gffkit.complement_annotations.complement_annotations` | دالة |
| `جفكيت_كومبليمينت_انوتاتيونس_ماك_سينثيتيك_يد` | `gffkit.complement_annotations.make_synthetic_id` | دالة |
| `جفكيت_كومبليمينت_انوتاتيونس_ميرج_ساورك_ناميس` | `gffkit.complement_annotations.merge_source_names` | دالة |
| `جفكيت_كومبليمينت_انوتاتيونس_ميرج_ينتيرفالس` | `gffkit.complement_annotations.merge_intervals` | دالة |
| `جفكيت_كومبليمينت_انوتاتيونس_مين` | `gffkit.complement_annotations.main` | دالة |
| `جفكيت_كومبليمينت_انوتاتيونس_وفيرلابس_1_د` | `gffkit.complement_annotations.overlaps_1d` | دالة |
| `جفكيت_كومبليمينت_انوتاتيونس_ونيكويفي_فيتور_تري` | `gffkit.complement_annotations.uniquify_feature_tree` | دالة |
| `جفكيت_كومبليمينت_انوتاتيونس_يبرينت` | `gffkit.complement_annotations.eprint` | دالة |
| `جفكيت_مين_بويلد_بارسير` | `gffkit.main.build_parser` | دالة |
| `جفكيت_مين_كمد_أضف_وتر` | `gffkit.main.cmd_add_utr` | دالة |
| `جفكيت_مين_كمد_جلب_الأطول_ترانسكريبت` | `gffkit.main.cmd_get_longest_transcript` | دالة |
| `جفكيت_مين_كمد_حالة` | `gffkit.main.cmd_stat` | دالة |
| `جفكيت_مين_كمد_ديتيكت_بريدج` | `gffkit.main.cmd_detect_bridge` | دالة |
| `جفكيت_مين_كمد_ريبير_وفيرسبليت` | `gffkit.main.cmd_repair_oversplit` | دالة |
| `جفكيت_مين_كمد_رينام_رتّب` | `gffkit.main.cmd_rename_sort` | دالة |
| `جفكيت_مين_كمد_كومبليمينت` | `gffkit.main.cmd_complement` | دالة |
| `جفكيت_مين_كمد_ينتيجرات` | `gffkit.main.cmd_integrate` | دالة |
| `جفكيت_مين_مين` | `gffkit.main.main` | دالة |
| `جفكيت_وفيرسبليت_تشينس_اسيمبل_باثس` | `gffkit.oversplit_chains.assemble_paths` | دالة |
| `جفكيت_وفيرسبليت_تشينس_سبانس_زوج` | `gffkit.oversplit_chains.spans_pair` | دالة |
| `جفكيت_وفيرسبليت_تشينس_ستيتش_مسار` | `gffkit.oversplit_chains.stitch_path` | دالة |
| `جفكيت_وفيرسبليت_تشينس_سكان_سلسلة_باثس` | `gffkit.oversplit_chains.scan_chain_paths` | دالة |
| `جفكيت_وفيرسبليت_تشينس_سوبورتيد_باثس` | `gffkit.oversplit_chains.supported_paths` | دالة |
| `جفكيت_وفيرسبليت_تشينس_كليب_بريدج` | `gffkit.oversplit_chains.clip_bridge` | دالة |
| `جفكيت_وفيرسبليت_تشينس_مسار_سوبورت` | `gffkit.oversplit_chains.path_support` | دالة |
| `جفكيت_وفيرسبليت_تشينس_ميرج_باثس` | `gffkit.oversplit_chains.merge_paths` | دالة |
| `جفكيت_وفيرسبليت_ريكونستروكتيون_اتحاد_ينتيرفالس` | `gffkit.oversplit_reconstruction.union_intervals` | دالة |
| `جفكيت_وفيرسبليت_ريكونستروكتيون_بروتين_يدس` | `gffkit.oversplit_reconstruction.protein_ids` | دالة |
| `جفكيت_وفيرسبليت_ريكونستروكتيون_بروجيكت_ينتيرفال` | `gffkit.oversplit_reconstruction.project_interval` | دالة |
| `جفكيت_وفيرسبليت_ريكونستروكتيون_ترانسكريبت_تسلسل` | `gffkit.oversplit_reconstruction.transcript_sequence` | دالة |
| `جفكيت_وفيرسبليت_ريكونستروكتيون_حمّل_بروتينس` | `gffkit.oversplit_reconstruction.load_proteins` | دالة |
| `جفكيت_وفيرسبليت_ريكونستروكتيون_ديكود_يكسونس` | `gffkit.oversplit_reconstruction.decode_exons` | دالة |
| `جفكيت_وفيرسبليت_ريكونستروكتيون_ريكونستروكت` | `gffkit.oversplit_reconstruction.reconstruct` | دالة |
| `جفكيت_وفيرسبليت_ريكونستروكتيون_سلسلة` | `gffkit.oversplit_reconstruction.chain` | دالة |
| `جفكيت_وفيرسبليت_ريكونستروكتيون_سيجار_يكسونس` | `gffkit.oversplit_reconstruction.cigar_exons` | دالة |
| `جفكيت_وفيرسبليت_ريكونستروكتيون_سيرتش_بروتين_ليبراري` | `gffkit.oversplit_reconstruction.search_protein_library` | دالة |
| `جفكيت_وفيرسبليت_ريكونستروكتيون_فاليدات_ريفيرينك` | `gffkit.oversplit_reconstruction.validate_reference` | دالة |
| `جفكيت_وفيرسبليت_ريكونستروكتيون_كانونيكال_سبليسيس` | `gffkit.oversplit_reconstruction.canonical_splices` | دالة |
| `جفكيت_وفيرسبليت_ريكونستروكتيون_كودينج_كوفيراج` | `gffkit.oversplit_reconstruction.coding_coverage` | دالة |
| `جفكيت_وفيرسبليت_ريكونستروكتيون_كومبليت_ورفس` | `gffkit.oversplit_reconstruction.complete_orfs` | دالة |
| `جفكيت_وفيرسبليت_ريكونستروكتيون_ماك_موديل` | `gffkit.oversplit_reconstruction.make_model` | دالة |
| `جفكيت_وفيرسبليت_ريكونستروكتيون_نورماليز_بروتين_ليبراري` | `gffkit.oversplit_reconstruction.normalize_protein_library` | دالة |
| `جفكيت_وفيرسبليت_ريكونستروكتيون_هومولوجي` | `gffkit.oversplit_reconstruction.homology` | دالة |
| `جفكيت_وفيرسبليت_ريكونستروكتيون_يملك_فول_تارجيت_ستروكتور` | `gffkit.oversplit_reconstruction.has_full_target_structure` | دالة |
| `جفكيت_وفيرسبليت_ريكونستروكتيون_ينكود_يكسونس` | `gffkit.oversplit_reconstruction.encode_exons` | دالة |
| `جفكيت_وفيرسبليت_سوبورتيد_انوتاتيد_سيجمينتس` | `gffkit.oversplit_supported.annotated_segments` | دالة |
| `جفكيت_وفيرسبليت_سوبورتيد_بريبار_ستروكتوريس` | `gffkit.oversplit_supported.prepare_structures` | دالة |
| `جفكيت_وفيرسبليت_سوبورتيد_ستيتش_عند_جونكتيون` | `gffkit.oversplit_supported.stitch_at_junction` | دالة |
| `جفكيت_وفيرسبليت_سوبورتيد_سوبورتيد_يدجيس` | `gffkit.oversplit_supported.supported_edges` | دالة |
| `جفكيت_وفيرسبليت_سوبورتيد_فهرس_يفيدينك` | `gffkit.oversplit_supported.index_evidence` | دالة |
| `جفكيت_وفيرسبليت_سوبورتيد_كانديدات_وبسيرفاتيونس` | `gffkit.oversplit_supported.candidate_observations` | دالة |
| `جفكيت_وفيرسبليت_سوبورتيد_كانديدات_يفيدينك` | `gffkit.oversplit_supported.candidate_evidence` | دالة |
| `جفكيت_وفيرسبليت_سوبورتيد_كوليكت_لوكال_ريدس` | `gffkit.oversplit_supported.collect_local_reads` | دالة |
| `جفكيت_وفيرسبليت_سوبورتيد_كوليكتيف_سوبورت` | `gffkit.oversplit_supported.collective_support` | دالة |
| `جفكيت_وفيرسبليت_سوبورتيد_كومباتيبل_بارتيال` | `gffkit.oversplit_supported.compatible_partial` | دالة |
| `جفكيت_وفيرسبليت_سوبورتيد_لو_ينديل` | `gffkit.oversplit_supported.low_indel` | دالة |
| `جفكيت_وفيرسبليت_سوبورتيد_وبسيرفاتيون_مفتاح` | `gffkit.oversplit_supported.observation_key` | دالة |
| `جفكيت_يسوسيق_خيارات_أضف_يسوسيق_ارجومينتس` | `gffkit.isoseq_options.add_isoseq_arguments` | دالة |
| `جفكيت_يسوسيق_خيارات_افتراضي_يسوسيق_ريبورت` | `gffkit.isoseq_options.default_isoseq_report` | دالة |
| `جفكيت_يسوسيق_خيارات_اقرأ_بام_قائمة` | `gffkit.isoseq_options.read_bam_list` | دالة |
| `جفكيت_يسوسيق_خيارات_فاليدات_يسوسيق_ارجس` | `gffkit.isoseq_options.validate_isoseq_args` | دالة |
| `جفكيت_يسوسيق_خيارات_يسوسيق_كلي_ارجس` | `gffkit.isoseq_options.isoseq_cli_args` | دالة |
| `جفكيت_يسوسيق_ديسكوفيري_اكتب_يسوسيق_ريبورت` | `gffkit.isoseq_discovery.write_isoseq_report` | دالة |
| `جفكيت_يسوسيق_ديسكوفيري_ديسكوفير_يسوسيق_كانديداتيس` | `gffkit.isoseq_discovery.discover_isoseq_candidates` | دالة |
| `جفكيت_يسوسيق_ديسكوفيري_لونج_جونكتيون` | `gffkit.isoseq_discovery.LongJunction` | دالة |
| `جفكيت_يسوسيق_ديسكوفيري_ميرج_ويث_جف_كانديداتيس` | `gffkit.isoseq_discovery.merge_with_gff_candidates` | دالة |
| `جفكيت_ريبير_وفيرسبليت_جينيس_BIN_SIZE` | `gffkit.repair_oversplit_genes.BIN_SIZE` | ثابت |
| `جفكيت_كومبليمينت_انوتاتيونس_روت_ينتيرفال_فهرس_BIN_SIZE` | `gffkit.complement_annotations.RootIntervalIndex.BIN_SIZE` | ثابت |
