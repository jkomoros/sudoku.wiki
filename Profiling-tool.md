Run `go test -run=XXX -bench=BenchmarkHumanSolve -cpuprofile=cpu.out`

Then run `go tool pprof --pdf sudoku.test cpu.out > result.pdf`