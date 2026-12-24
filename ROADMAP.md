# Research roadmap

1. Reproduce the missing-cursor failure / 复核无光标样本与动作转换
2. Validate screen targets against offline replay geometry / 核验离线回放与屏幕单位的对应
3. Evaluate detection and role assignment on visible bars / 核验可见血条、阵营与类别
4. Measure camera compensation and track continuity / 测量镜头补偿与跟踪连续性
5. Train matched controls with and without human cursor signals / 训练有无真人光标的配对策略
6. Test directed attack timing and candidate ranking / 验证定向攻击时机和候选排序
7. Seal models and scoring rules before independent evaluation / 在独立评分前封存模型和规则
8. Score frozen policies on unseen games / 对新比赛执行封存评估
9. Check read-only inference, review and data controls / 核验只读推理、复盘和数据控制
10. Review evidence and document remaining gaps / 审查交付证据与未解问题

Further work requires matched consented demonstrations, independent players, new versions and validated visual targets. Live game inputs are out of scope.

## Next protocol · 0.5

Validate self identity and target scarcity with independent annotators. Test first-attack timing and the similar-creep weakness on a new blinded cohort. Separate raw human demonstrations by consent and match. Keep deployment observation-only.
