[Welcome to the ComplexHeatmap-reference wiki!
](https://github.com/composarc/ComplexHeatmap-reference/wiki/)

https://composarc.github.io/ComplexHeatmap-reference/book/genome-level-heatmap.html

![image](https://github.com/user-attachments/assets/bccbb9a9-b1b6-410d-89db-6751db271ef0)

https://jokergoo.github.io/2020/05/21/make-circular-heatmaps/

![image](https://github.com/user-attachments/assets/780b54fe-0a9d-4db9-980c-04a01b381b4f)


https://composarc.github.io/ComplexHeatmap-reference/book/more-examples.html

![image](https://github.com/user-attachments/assets/f8646ff7-5b40-4c01-a904-13fbfdabd31b)

```
mat = readRDS(system.file("extdata", "measles.rds", package = "ComplexHeatmap"))
ha1 = HeatmapAnnotation(
    dist1 = anno_barplot(
        colSums(mat), 
        bar_width = 1, 
        gp = gpar(col = "white", fill = "#FFE200"), 
        border = FALSE,
        axis_param = list(at = c(0, 2e5, 4e5, 6e5, 8e5),
            labels = c("0", "200k", "400k", "600k", "800k")),
        height = unit(2, "cm")
    ), show_annotation_name = FALSE)
ha2 = rowAnnotation(
    dist2 = anno_barplot(
        rowSums(mat), 
        bar_width = 1, 
        gp = gpar(col = "white", fill = "#FFE200"), 
        border = FALSE,
        axis_param = list(at = c(0, 5e5, 1e6, 1.5e6),
            labels = c("0", "500k", "1m", "1.5m")),
        width = unit(2, "cm")
    ), show_annotation_name = FALSE)
year_text = as.numeric(colnames(mat))
year_text[year_text %% 10 != 0] = ""
ha_column = HeatmapAnnotation(
    year = anno_text(year_text, rot = 0, location = unit(1, "npc"), just = "top")
)
col_fun = colorRamp2(c(0, 800, 1000, 127000), c("white", "cornflowerblue", "yellow", "red"))
ht_list = Heatmap(mat, name = "cases", col = col_fun,
    cluster_columns = FALSE, show_row_dend = FALSE, rect_gp = gpar(col= "white"), 
    show_column_names = FALSE,
    row_names_side = "left", row_names_gp = gpar(fontsize = 8),
    column_title = 'Measles cases in US states 1930-2001\nVaccine introduced 1961',
    top_annotation = ha1, bottom_annotation = ha_column,
    heatmap_legend_param = list(at = c(0, 5e4, 1e5, 1.5e5), 
        labels = c("0", "50k", "100k", "150k"))) + ha2
draw(ht_list, ht_gap = unit(3, "mm"))
decorate_heatmap_body("cases", {
    i = which(colnames(mat) == "1961")
    x = i/ncol(mat)
    grid.lines(c(x, x), c(0, 1), gp = gpar(lwd = 2, lty = 2))
    grid.text("Vaccine introduced", x, unit(1, "npc") + unit(5, "mm"))
})
```

https://composarc.github.io/ComplexHeatmap-reference/IcoMoon-Free-master/IcoMoon-Free.pdf

![image](https://github.com/user-attachments/assets/8933b629-b069-4d5b-b316-d3a20daf8390)

https://icomoon.io/app/#/select

![image](https://github.com/user-attachments/assets/15ef89ec-0a08-472c-8cc4-0ad224faa984)

https://icomoon.io/

![image](https://github.com/user-attachments/assets/156592e5-432e-4199-9e6f-895789c47fd6)

