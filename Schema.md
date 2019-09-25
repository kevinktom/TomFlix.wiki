## **Database Schema**


% Please add the following required packages to your document preamble:
% \usepackage[table,xcdraw]{xcolor}
% If you use beamer only pass "xcolor=table" option, i.e. \documentclass[xcolor=table]{beamer}
\begin{table}[]
\begin{tabular}{
>{\columncolor[HTML]{FFFFFF}}l ll}
\textbf{column name} & \textbf{data type} & \textbf{details}          \\
id                   & integer            & not null, primary key     \\
username             & string             & not null, indexed, unique \\
email                & string             & not null, indexed, unique \\
password\_digest     & string             & not null                  \\
session\_token       & string             & not null, indexed, unique \\
created\_at          & datetime           & not null                  \\
updated\_at          & datetime           & not null                 
\end{tabular}
\end{table}