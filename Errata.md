## ex802
* Step 3: setReadable で下記のエラー

```
> cprof.up.bp.fisher <- setReadable(cprof.up.bp.fisher, org.Mm.eg.db, 'ENSEMBL')
.testForValidKeys(x, keys, keytype, fks) でエラー: 
  None of the keys entered are valid keys for 'ENSEMBL'. Please use the keys method to see a listing of valid arguments.
```

  * enrichGO の仕様が変わったようで、下記のコマンドで得られるリストがENSEMBLのIDになっていない
  * @keytype ENTREZID, @gene が数字なことに注目。
```
> cprof.up.bp.fisher <- enrichGO(gene=upregGenes, universe=allGenes, OrgDb=org.Mm.eg.db, ont="BP", keyType="ENSEMBL", pvalueCutoff=0.01
> cprof.up.bp.fisher
#
# over-representation test
#
#...@organism 	 Mus musculus 
#...@ontology 	 BP 
#...@keytype 	 ENTREZID 
#...@gene 	 chr [1:518] "13136" "18613" "77446" "20728" "380711" "23792" "242570" "11433" "16408" "14166" "28240" "73914" "195727" "232035" "215798" ...
#...pvalues adjusted by 'BH' with cutoff < 0.01
#...104 enriched terms found
 - 省略 -
```

  * cprof.up.bp.fisher オブジェクトの @geneスロットをENSEMBL ID に書き換える
  * @gene が変化したことに注目。
```
> cprof.up.bp.fisher@gene=select(org.Mm.eg.db, keys=cprof.up.bp.fisher@gene, keytype='ENTREZID', columns='ENSEMBL')$ENSEMBL
> cprof.up.bp.fisher
#
# over-representation test
#
#...@organism 	 Mus musculus 
#...@ontology 	 BP 
#...@keytype 	 ENTREZID 
#...@gene 	 chr [1:518] "ENSMUSG00000026399" "ENSMUSG00000020717" "ENSMUSG00000075254" "ENSMUSG00000004359" "ENSMUSG00000038807" "ENSMUSG00000025964" ...

- 省略 -
```

  * 以下続きを実行する

```
> cprof.up.bp.fisher <- setReadable(cprof.up.bp.fisher, 'org.Mm.eg.db', 'ENSEMBL')
> cnetplot(cprof.up.bp.fisher)
> upsetplot(cprof.up.bp.fisher)
```


<img width="839" height="105" alt="image" src="https://github.com/user-attachments/assets/5b448fc2-9bc8-4cf5-9f08-762e694c3008" />



