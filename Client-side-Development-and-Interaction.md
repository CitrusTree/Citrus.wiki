Citrus will use the Escher Web UI framework (http://escher-jl.org/) to generate client-side HTML, CSS, and JavaScript. Coding for all of those languages is done entirely in Julia. Escher is:

* A web server for 2016. Escher's built-in web server allows you to create interactive UIs with very little code. It takes care of messaging between Julia and the browser under-the-hood. It can also hot-load code: you can see your UI evolve as you save your changes to it.
* A rich functional library of UI components. the built-in library functions support Markdown, Signal widgets, TeX-style Layouts, Styling, TeX, Code, Behaviors, Tabs, Menus, Slideshows, Plots (via Gadfly, Vega, VegaLite) and Vector Graphics (via Compose) –everything a Julia programmer would need to effectively visualize data or to create user-facing GUIs.
* The API comprehensively covers features from HTML and CSS, and also provides advanced features. Its user merely needs to know how to write code in Julia.

Escher functionality is based on the Web Components Standard. The key facility of the Web Components spec is that it gives developers the ability to create their own custom HTML elements which can have pre-defined behavior which can interact with its parent / sibling / child elements.  [ https://github.com/shashi/Escher.jl ]

Escher's layout model is based on the new [CSS Flexbox model](https://www.w3.org/TR/css-flexbox-1/) of web page layout.

Because all client and server coding is done in the same language (Julia) with the same library (Escher), interaction between the two can be and is handled by Escher. This greatly simplifies web UI coding for Citrus, since all Escher components will be wrapped by Citrus. 

Working examples of Escher in action can be found at the Escher web site.

##### An Entire Minesweeper Game In 70 Source Lines of Code (SLOC) #####

The power of Julia and Escher can be seen in the following example, which specifies this entire minesweeper game in 70 lines of code. The generated code runs entirely in the browser. However, when the Julia code is changed on the server, the HTML, CSS, and JavaScript code are automatically regenerated and uploaded to the browser ("hot loading") without having to stop the game.


    using Colors
    using Lazy
    
    #### Model ####
    
    @defonce immutable Board{lost}
        uncovered::AbstractMatrix
        mines::AbstractMatrix
    end
    newboard(m, n, minefraction=0.2) =
    Board{false}(fill(-1, (m, n)), rand(m, n) .< minefraction)

    function mines_around(board, i, j)
        m, n = size(board.mines)
        a = max(1, i-1)
        b = min(i+1, m)
        c = max(1, j-1)
        d = min(j+1, n)
        sum(board.mines[a:b, c:d])
    end

    ### Update ###

    next(board::Board{true}, move) = board

    function next(board, move)
        i, j = move
        if board.mines[i, j]
            return Board{true}(board.uncovered, board.mines) # Game over
        else
            uncovered = copy(board.uncovered)
            if uncovered[i, j] == -1
                uncovered[i, j] = mines_around(board, i, j)
            end
            return Board{false}(uncovered, board.mines)
        end
    end

    movesᵗ = Signal((0, 0))
    initial_boardᵗ = Signal(Board, newboard(10, 10))
    boardᵗ = flatten(
        map(initial_boardᵗ) do b
            foldp(next, b, movesᵗ; typ=Board)
        end
    )

    ### View ###

    colors = ["#fff", colormap("reds", 7)]
    box(content, color) =
        inset(Escher.middle,
            fillcolor(color, size(4em, 4em, empty)),
            Escher.fontsize(2em, content)) |> paper(1) |> pad(0.2em)
    number(x) = box(x == -1 ? "" : string(x) |> fontweight(800), colors[x+2])
    mine = box(icon("report"), "#e58")
    
    tile(board::Board{true}, i, j) =
        board.mines[i, j] ? mine : number(board.uncovered[i, j])
    tile(board, i, j) =
        constant((i, j), clickable(number(board.uncovered[i, j]))) >>> movesᵗ
    gameover = vbox(
            title(2, "Game Over!") |> pad(1em),
            addinterpreter( _ -> newboard(10, 10),
                            broadcast(button("Start again"))) >>> initial_boardᵗ
        ) |> pad(1em) |> fillcolor("white")

    function showboard{lost}(board::Board{lost})
        m, n = size(board.mines)
        b = hbox([vbox([tile(board, i, j) for j in 1:m]) for i in 1:n])
        lost ? inset(Escher.middle, b, gameover) : b
    end

    function main(window)
        push!(window.assets, "widgets")
        map(boardᵗ) do board
            vbox(
               vskip(2em),
               title(3, "minesweeper"),
               vskip(2em),
               showboard(board),
            ) |> packacross(center)
        end
    end