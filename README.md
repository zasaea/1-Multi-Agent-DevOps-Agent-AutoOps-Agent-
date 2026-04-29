# 1-Multi-Agent-DevOps-Agent-AutoOps-Agent-
基于 Multi-Agent 协作的自动化全链路 DevOps 运维与故障自愈 Agent 系统 (AutoOps-Agent)
代码实现部分
import operator
from typing import Annotated, List, TypedDict, Union
from langchain_openai import ChatOpenAI
from langchain_core.messages import BaseMessage, HumanMessage, AIMessage

# 1. 定义系统状态 (State) - 记录 Agent 之间的对话与调查证据
class AgentState(TypedDict):
    messages: Annotated[List[BaseMessage], operator.add]
    investigation_data: List[str]  # 存储调查过程中的日志、指标数据
    next_step: str                  # 控制下一步流向

# 2. 模拟工具集 (Tools) - 运维 Agent 可调用的能力
class DevOpsTools:
    @staticmethod
umentation_check(service_name: str):
        return f"Checking logs for {service_name}: Error 500 detected in last 5 mins."

    @staticmethod
    def check_db_status():
        return "Database connection pool usage: 98% (Warning: High Load)"

# 3. 定义核心 Agent 节点
class AutoOpsAgents:
    def __init__(self, model_name="gpt-4-turbo"):
        self.llm = ChatOpenAI(model=model_name, temperature=0)

    def investigator_agent(self, state: AgentState):
        """调查层 Agent：负责查询数据并进行逻辑推理"""
        print("--- [Investigator Agent] Analyzing alerts and investigating... ---")
        last_message = state['messages'][-1].content
        
        # 模拟工具调用逻辑 (Real implementation would use LangChain Tool Calling)
        evidence = DevOpsTools.umentation_check("Order-Service")
        db_info = DevOpsTools.check_db_status()
        
        new_evidence = f"Evidence found: {evidence} | {db_info}"
        
        # 使用 CoT (Chain of Thought) 进行推理
        prompt = f"Based on alert '{last_message}' and new evidence '{new_evidence}', identify the root cause."
        response = self.llm.invoke(prompt)
        
        return {
            "messages": [AIMessage(content=f"Analysis: {response.content}")],
            "investigation_data": [new_evidence],
            "next_step": "architect"
        }

    def architect_agent(self, state: AgentState):
        """决策层 Agent：负责生成修复方案"""
        print("--- [Architect Agent] Designing remediation plan... ---")
        analysis = state['messages'][-1].content
        
        prompt = f"Given the analysis '{analysis}', propose a safe remediation plan (e.g., Restart, Scale-up, or Rollback)."
        response = self.llm.invoke(prompt)
        
        return {
            "messages": [AIMessage(content=f"Proposed Plan: {response.content}")],
            "next_step": "executor"
        }

    def executor_agent(self, state: AgentState):
        """执行层 Agent：执行动作并验证"""
        print("--- [Executor Agent] Executing plan... ---")
        # 模拟执行操作
        plan = state['messages'][-1].content
        return {
            "messages": [AIMessage(content=f"Action Completed: {plan}. Status: Verified Clear.")],
            "next_step": "end"
        }

# 4. 构建工作流 (Graph Orchestration)
def run_auto_ops_workflow(initial_alert: str):
    agents = AutoOpsAgents()
    
    # 初始化状态
    state = {
        "messages": [HumanMessage(content=initial_alert)],
        "investigation_data": [],
        "next_step": "investigate"
    }

    # 模拟状态机流转 (Simplified Graph Runner)
    print(f"🚀 Starting AutoOps Workflow for alert: {initial_alert}\n")
    
    # Step 1: Investigator
    res1 = agents.investigator_agent(state)
    state.update(res1)
    print(f"🔍 Investigator Result: {state['messages'][-1].content}\n")

    # Step 2: Architect
    if state['next_step'] == "architect":
        res2 = agents.architect_agent(state)
        state.update(res2)
        print(f"💡 Architect Plan: {state['messages'][-1].content}\n")

    # Step 3: Executor
    if state['next_step'] == "executor":
        res3 = agents.executor_agent(state)
        state.update(res3)
        print(f"✅ Executor Result: {state['messages'][-1].content}\n")

    print("🏁 Workflow Finished Successfully.")

# 运行演示
if __name__ == "__main__":
    run_auto_ops_workflow("Alert: High latency detected in Order-Service microservice!")
