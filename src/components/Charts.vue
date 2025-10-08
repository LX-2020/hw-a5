<template>
  <div ref="chart"></div>
</template>

<script setup>
import { ref, onMounted, watch } from "vue";
import * as d3 from "d3";

const chart = ref(null);
const data = ref([])

onMounted(async() => {
  // If your CSV is inside /public folder, e.g. /public/data.csv
  const csvData = await d3.csv('/iris.csv')
  drawChart(csvData);
});



function drawChart(data) {
  const width = 928;
  const height = 928;
  const margin = { top: 20, right: 20, bottom: 30, left: 40 };

  const padding = 28;
  const columns = ["sepal.length", "sepal.width", "petal.length", "petal.width", "histogram"];
  console.log(columns)
  const size = (width - (columns.length + 1) * padding) / columns.length + padding;

  // Define the horizontal scales (one for each row).
  const x = columns.map(c => d3.scaleLinear()
      .domain(d3.extent(data, d => d[c]))
      .rangeRound([padding / 2, size - padding / 2]))

  // Define the companion vertical scales (one for each column).
  const y = x.map(x => x.copy().range([size - padding / 2, padding / 2]));

  console.log(x)
  const binsByCol = {};
    columns.forEach((col, i) => {
    const values = data.map(d => +d[col]).filter(v => !isNaN(v));
    const binGen = d3.bin()
      .domain(x[i].domain())
      .thresholds(20); // adjust bin count
    binsByCol[col] = binGen(values);
  });

  // Define the color scale.
  const color = d3.scaleOrdinal()
      .domain(data.map(d => d["variety"]))
      .range(d3.schemeCategory10);

  // Define the horizontal axis (it will be applied separately for each column).
  const axisx = d3.axisBottom()
      .ticks(6)
      .tickSize(size * (columns.length-1));
  const xAxis = g => g.selectAll("g").data(x).join("g")
      .attr("transform", (d, i) => `translate(${i * size},0)`)
      .each(function(d) { return d3.select(this).call(axisx.scale(d)); })
      .call(g => g.select(".domain").remove())
      .call(g => g.selectAll(".tick line").attr("stroke", "#ddd"));

  // Define the vertical axis (it will be applied separately for each row).
  const axisy = d3.axisLeft()
      .ticks(6)
      .tickSize(-size * (columns.length-1));
  const yAxis = g => g.selectAll("g").data(y).join("g")
      .attr("transform", (d, i) => `translate(0,${i * size})`)
      .each(function(d) { return d3.select(this).call(axisy.scale(d)); })
      .call(g => g.select(".domain").remove())
      .call(g => g.selectAll(".tick line").attr("stroke", "#ddd"));

  const svg = d3.select(chart.value)
    .append("svg")
    .attr("width", width)
    .attr("height", height)
    .attr("viewBox", [-padding, 0, width, height]);

  const tooltip = d3.select("body").append("div")
  .style("position", "absolute")
  .style("background", "white")
  .style("border", "1px solid #ccc")
  .style("padding", "5px 8px")
  .style("border-radius", "4px")
  .style("pointer-events", "none")
  .style("font-size", "12px")
  .style("display", "none");

  svg.append("style")
      .text(`circle.hidden { fill: #000; fill-opacity: 1; r: 1px; }`);

  svg.append("g")
      .call(xAxis);

  svg.append("g")
      .call(yAxis);

  const cell = svg.append("g")
    .selectAll("g")
    .data(d3.cross(d3.range(columns.length), d3.range(columns.length)))
    .join("g")
      .attr("transform", ([i, j]) => `translate(${i * size},${j * size})`);

  
  cell.append("rect")
      .attr("fill", "none")
      .attr("stroke", "#aaa")
      .attr("x", padding / 2 + 0.5)
      .attr("y", padding / 2 + 0.5)
      .attr("width", size - padding)
      .attr("height", size - padding);


 cell.each(function([i, j]) {
    if (i < columns.length - 1 && j < columns.length - 1){
      d3.select(this) 
        .append("g") 
        .call(
          d3.brush()
            .extent([[padding / 2, padding / 2], [size - padding / 2, size - padding / 2]])
            .on("start", () => tooltip.style("display", "none"))
            .on("brush", (event) => {
              const [[x0, y0], [x1, y1]] = event.selection;
              svg.selectAll("circle") 
                .classed("hidden", 
                  d => x0 > x[i](d[columns[i]]) || x1 < x[i](d[columns[i]]) || 
                      y0 > y[j](d[columns[j]]) || y1 < y[j](d[columns[j]]) );
            })
            .on("end", (event) => {
              if (!event.selection) 
                svg.selectAll("circle").classed("hidden", false);
            })
        );
    
    if (typeof window.selectedPoint === "undefined") {
    window.selectedPoint = null;
  }

    d3.select(this).selectAll("circle")
      .data(data.filter(d => !isNaN(d[columns[i]]) && !isNaN(d[columns[j]])))
      .join("circle")
        .attr("cx", d => x[i](d[columns[i]]))
        .attr("cy", d => y[j](d[columns[j]]))
        .attr("r", 3.5)
        .attr("fill-opacity", 0.7)
        .attr("fill", d => color(d["variety"]))
    
     .on("click", function(event, d) {
      if (window.selectedPoint === d) {        
        // reset the selected point
        window.selectedPoint = null;
        d3.selectAll("circle")
          .attr("stroke", null)
          .attr("r", 3.5)
          .attr("fill-opacity", 0.7);
        d3.selectAll(".hist-highlight")
          .classed("hist-highlight", false)
          .attr("fill-opacity", 1)
          .attr("fill", function() {
            return d3.select(this).classed("histY") ? d3.interpolateBlues(0.5) : d3.interpolateBlues(0.5);
          });
        tooltip.style("display", "none");
      } 
      else 
      {
        window.selectedPoint = d;
        // highlight the selected point
        d3.selectAll("circle")
          .attr("r", p => (p === d ? 6 : 3.5))
          .attr("fill-opacity", p => (p === d ? 1 : 0.3));

        tooltip
            .style("display", "block")
            .style("left", event.pageX + 10 + "px")
            .style("top", event.pageY - 20 + "px")
            .html(
              `<strong>${d.variety}</strong><br>${columns[i]}: ${(+d[columns[i]]).toFixed(2)}<br>${columns[j]}: ${(+d[columns[j]]).toFixed(2)}`
            );
      }
  });


  } //endofIf
  // right histogram
  else if (i === columns.length - 1 && j < columns.length - 1) {
    const values = data.map(d => +d[columns[j]]).filter(v => !isNaN(v));
    const bins = d3.bin()
      .domain(y[j].domain())   
      .thresholds(20)(values);

    const xHist = d3.scaleLinear()
      .domain([0, d3.max(bins, d => d.length)])
      .range([padding / 2, size - padding / 2]);

    const histColor = d3.scaleSequential(d3.interpolateBlues)
      .domain([0, d3.max(bins, d => d.length)]);

    d3.select(this).selectAll("rect.histY")
      .data(bins)
      .join("rect")
        .attr("class", `histY histy-${columns[j]}`)
        .attr("x", padding / 2)
        .attr("y", d => y[j](d.x1))   
        .attr("width", d => xHist(d.length) - padding / 2)
        .attr("height", d => Math.max(0, y[j](d.x0) - y[j](d.x1)))
        .attr("fill", d => histColor(d.length))
        .on("click", function(event, bin) {
          const col = columns[j];
          const x0 = bin.x0;
          const x1 = bin.x1;

          const selected = data.filter(d => +d[col] >= x0 && +d[col] < x1);

      if (window.selectedBin && window.selectedBin.col === col &&
          window.selectedBin.x0 === x0 && window.selectedBin.x1 === x1) {
        window.selectedBin = null;
        d3.selectAll("circle")
          .attr("r", 3.5)
          .attr("fill-opacity", 0.7);
        d3.selectAll(".hist-highlight").remove();
        return;
      }

      window.selectedBin = { col, x0, x1 };

      d3.selectAll("circle")
        .attr("r", d => (+d[col] >= x0 && +d[col] < x1) ? 6 : 3.5)
        .attr("fill-opacity", d => (+d[col] >= x0 && +d[col] < x1) ? 1 : 0.3);

      d3.selectAll(".hist-highlight").remove();
      d3.select(this.parentNode)
        .append("rect")
          .attr("class", "hist-highlight")
          .attr("x", d3.select(this).attr("x"))
          .attr("y", d3.select(this).attr("y"))
          .attr("width", d3.select(this).attr("width"))
          .attr("height", d3.select(this).attr("height"))
          .attr("fill", "orange")
          .attr("opacity", 0.8);
});

;
  }
  //bottom histogram
  else if (i < columns.length - 1 && j === columns.length - 1) {
    const values = data.map(d => +d[columns[i]]).filter(v => !isNaN(v));
    const bins = d3.bin()
      .domain(x[i].domain())   
      .thresholds(20)(values);
    const yHist = d3.scaleLinear()
      .domain([0, d3.max(bins, d => d.length)])
      .range([0, size - padding]);

    const histColor = d3.scaleSequential(d3.interpolateBlues)
      .domain([0, d3.max(bins, d => d.length)]);

    d3.select(this).selectAll("rect.histX")
      .data(bins)
      .join("rect")
        .attr("class", `histx histx-${columns[i]}`)
        .attr("x", d => x[i](d.x0))
        .attr("y", d => (size - padding / 2) - yHist(d.length))   // scale for positioning
        .attr("width", d => Math.max(0, x[i](d.x1) - x[i](d.x0)-1))
        .attr("height", d => yHist(d.length))
        .attr("fill", d => histColor(d.length))
        .on("click", function(event, bin) {
          const col = columns[i];
          const x0 = bin.x0;
          const x1 = bin.x1;
          const selected = data.filter(d => +d[col] >= x0 && +d[col] < x1);
      if (window.selectedBin && window.selectedBin.col === col &&
          window.selectedBin.x0 === x0 && window.selectedBin.x1 === x1) {
          window.selectedBin = null;
          d3.selectAll("circle")
            .attr("r", 3.5)
            .attr("fill-opacity", 0.7);
          d3.selectAll(".hist-highlight").remove();
          return;
        }

      window.selectedBin = { col, x0, x1 };
      d3.selectAll("circle")
        .attr("r", d => (+d[col] >= x0 && +d[col] < x1) ? 6 : 3.5)
        .attr("fill-opacity", d => (+d[col] >= x0 && +d[col] < x1) ? 1 : 0.3);

      d3.selectAll(".hist-highlight").remove();
      d3.select(this.parentNode)
        .append("rect")
          .attr("class", "hist-highlight")
          .attr("x", d3.select(this).attr("x"))
          .attr("y", d3.select(this).attr("y"))
          .attr("width", d3.select(this).attr("width"))
          .attr("height", d3.select(this).attr("height"))
          .attr("fill", "orange")
          .attr("opacity", 0.8);
});

  }

});//endofCelleach

  const circle = cell.selectAll("circle")
      .attr("r", 3.5)
      .attr("fill-opacity", 0.7)
      .attr("fill", d => color(d["variety"]));

  // Ignore this line if you don't need the brushing behavior.
   //cell.call(brush, circle, svg, data, {padding, size, x, y, columns});
  
  svg.append("g")
      .style("font", "bold 10px sans-serif")
      .style("pointer-events", "none")
    .selectAll("text")
    .data(columns)
    .join("text")
      .attr("transform", (d, i) => `translate(${i * size},${i * size})`)
      .attr("x", padding)
      .attr("y", padding)
      .attr("dy", ".71em")
      .text(d => d);

  svg.property("value", [])

}

//
function brush(cell, circle, svg, data, {padding, size, x, y, columns}) {
  const brush = d3.brush()
      .extent([[padding / 2, padding / 2], [size - padding / 2, size - padding / 2]])
      .on("start", brushstarted)
      .on("brush", brushed)
      .on("end", brushended);

  cell.call(brush);
  
  let brushCell;

  // Clear the previously-active brush, if any.
  function brushstarted() {
    if (brushCell !== this) {
      d3.select(brushCell).call(brush.move, null);
      brushCell = this;
    }
  }

  // Highlight the selected circles.
  function brushed({selection}, [i, j]) {
    let selected = [];
    if (selection) {
      const [[x0, y0], [x1, y1]] = selection; 
      circle.classed("hidden",
        d => x0 > x[i](d[columns[i]])
          || x1 < x[i](d[columns[i]])
          || y0 > y[j](d[columns[j]])
          || y1 < y[j](d[columns[j]]));
      selected = data.filter(
        d => x0 < x[i](d[columns[i]])
          && x1 > x[i](d[columns[i]])
          && y0 < y[j](d[columns[j]])
          && y1 > y[j](d[columns[j]]));
    }
    svg.property("value", selected).dispatch("input");
  }

  // If the brush is empty, select all circles.
  function brushended({selection}) {
    if (selection) return;
    svg.property("value", []).dispatch("input");
    circle.classed("hidden", false);
  }
}
</script>

<style scoped>
svg {
  font-family: sans-serif;
}
</style>
