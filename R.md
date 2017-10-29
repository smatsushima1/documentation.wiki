### Contents

- [Multiple dnorms on same graph](https://github.com/smatsushima1/home/wiki/R#multiple-dnorms-on-same-graph)
- [Horizontal bar graph](https://github.com/smatsushima1/home/wiki/R#horizontal-bar-graph)

### Multiple dnorms on same graph

```r
x <- 0:100
plot(x,
     dnorm(x, 50, 10),
     type="l",
     lwd=2,
     xlab="x-axis",
     ylab="y-axis",
     ylim=c(0, .08), 
     main="Multiple dnorms")
lines(x,
      dnorm(x, 50, 5),
      type="l",
      lwd=2,
      col="red")
legend("topright",
       c("m=50, sd=10", "m=50, sd=5"),
       lty=c(1, 1),
       lwd=c(2, 2),
       col=c("black", "red"))
```

[[/references/r_multiple_dnorms.png]]

---

### Horizontal bar graph

```r
library(ggplot2)
library(scales)

no <- 1

yes <- 9

total <- no + yes

sys_date <- Sys.Date()
sys_date <- format(sys_date, format = "%m-%d-%Y")

chart_title <- "Chart made on"
chart_title <- paste(chart_title, sys_date)

df <- data.frame(Outcome = c("No", "Yes", "Total"),
                 Number = c(no, yes, total))

ggplot(data = df, aes(x = Outcome, y = Number, fill = Outcome)) +
  ggtitle(chart_title) +
  coord_flip() +
  geom_bar(stat = "identity") +
  scale_fill_manual(values = c("#FF3333", "#33CC00", "#3333FF")) +
  scale_y_continuous(breaks = pretty_breaks()) +
  theme_classic() +
  theme(legend.position = "none",
        axis.title.x = element_blank(),
        axis.title.y = element_blank(),
        plot.title = element_text(hjust = 0.5))
    
#  geom_text(aes(label = Outcome),
#            size = 5,
#            fontface = "bold",
#            position = position_stack(vjust = 0.5)) +
```

###### [Top](https://github.com/smatsushima1/home/wiki/R#contents)
