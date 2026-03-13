# Dheeksha-data-structure-16
#include <stdio.h>

int graph[4][4]={
    {0,1,1,0},
    {1,0,0,1},
    {1,0,0,1},
    {0,1,1,0}
};

int visited[4]={0};

void dfs(int v){
    printf("%d ",v);
    visited[v]=1;

    for(int i=0;i<4;i++){
        if(graph[v][i]==1 && !visited[i])
            dfs(i);
    }
}

int main(){
    printf("DFS Traversal:\n");
    dfs(0);
    return 0;
}
DFS Traversal:
0 1 3 2
