from fastapi import FastAPI,status,HTTPException
app=FastAPI()

cost_list={
1:{"amount":220.000,"desc":"mobile"},
2:{"amount":543.320,"desc":"tablet"},
3:{"amount":350.550,"desc":"laptop"},
4:{"amount":500.999,"desc":"pc"}
}

@app.get("/cost")
def costs():
    return(cost_list)

@app.post("/cost/new_cost",status_code=status.HTTP_200_OK)
def create_cost(cost:float,desc:str):
    new_id=max(cost_list,default=0)+1
    new_obj={"amount":cost,"desc":desc}
    cost_list[new_id]=new_obj
    return new_obj

#@app.get("/cost/{cost_id}")
#def fetch_cost(cost_id:int = path()):
  #  for cost_id in range(1,5,1):
 #       obj_id=cost_list[cost_id]
#        return obj_id

@app.get("/cost/{cost_id}",status_code=status.HTTP_200_OK)
def fetch_cost(cost_id:int):
    for key,value in cost_list.items():
        if cost_id==key:
            return cost_list[cost_id]
    else:
        #return "id does not exist"
        raise HTTPException(status_code=status.HTTP_404_NOT_FOUND,detail="id does not exist")


@app.put("/cost/{cost_id}",status_code=status.HTTP_200_OK)
def edit_cost(cost_id:int,cost:float,desc:str):
    for key in cost_list:
        if key==cost_id:
            cost_list[cost_id]={"amount":cost,"desc":desc}
            return cost_list
    raise HTTPException(status_code=status.HTTP_404_NOT_FOUND,detail="id does not exist")


#############
# @app.put("/cost/{cost_id}")
# def edit_cost(cost_id: int, cost: float, desc: str):

#     if cost_id not in cost_list:
#         raise HTTPException(
#             status_code=status.HTTP_404_NOT_FOUND,
#             detail="id does not exist"
#         )

#     cost_list.update({
#         cost_id: {
#             "amount": cost,
#             "desc": desc
#         }
#     })

#     return cost_list
# ###########


@app.delete("/cost/{cost_id}",status_code=status.HTTP_204_NO_CONTENT)
def del_cost(cost_id:int):
    if cost_id not in cost_list:
        raise HTTPException(status_code=status.HTTP_404_NOT_FOUND,detail="id does not exist")

    cost_list.pop(cost_id)
    return cost_list
