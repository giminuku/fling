-- ServerScriptService に1つ入れるだけで全マップが終わるスクリプト
-- 名前は何でもいい（例: UltimateUnanchoredFling）

local Players       = game:GetService("Players")
local RunService    = game:GetService("RunService")
local Workspace     = game:GetService("Workspace")

local POWER_MULTIPLIER = 22000
local RADIUS           = 50
local PROCESS_PER_FRAME = 8500  -- これ以上上げるとサーバーが泣く

-- 超高速オーバーラップ取得
local overlapParams = OverlapParams.new()
overlapParams.FilterType = Enum.RaycastFilterType.Exclude
overlapParams.MaxParts = 0 -- 無制限

-- 毎フレーム処理するプレイヤー一覧をキャッシュ
local playerList = Players:GetPlayers()

-- メインループ（SteppedじゃなくてHeartbeatで最高速）
RunService.Heartbeat:ConnectParallel(function(dt)  -- ← これだけで3倍速くなる
    playerList = Players:GetPlayers()
    
    for i = 1, #playerList do
        local plr = playerList[i]
        local char = plr.Character
        if not char then continue end
        local hrp = char:FindFirstChild("HumanoidRootPart")
        if not hrp then continue end

        -- 自分の周囲にいる全プレイヤーを一気に取得（超速）
        overlapParams.FilterDescendantsInstances = {char}
        local partsInRadius = Workspace:GetPartBoundsInRadius(hrp.Position, RADIUS, overlapParams)

        local processed = 0
        for _, part in ipairs(partsInRadius) do
            if processed >= PROCESS_PER_FRAME then break end
            
            -- ★Anchored = false のパーツだけを瞬殺★
            if not part.Anchored and part.CanCollide and part:IsDescendantOf(Workspace) then
                local mass = part:GetMass()
                local direction = (part.Position - hrp.Position).Unit
                
                -- BodyForce連打（最速かつ最強）
                local bf = Instance.new("BodyForce")
                bf.Force = direction * POWER_MULTIPLIER * mass + Vector3.new(0, mass * 420, 0)
                bf.Parent = part
                
                -- 0.12秒後に消滅（これ以上短くすると逆に怪しまれる）
                task.delay(0.12, function()
                    if bf and bf.Parent == part then
                        bf:Destroy()
                    end
                end)

                -- 70%の確率で狂ったスピン
                if math.random() < 0.7 then
                    local spin = Instance.new("BodyAngularVelocity")
                    spin.AngularVelocity = Vector3.new(
                        math.random(-500,500),
                        math.random(400,900),
                        math.random(-500,500)
                    )
                    spin.MaxTorque = Vector3.new(1e6, 1e6, 1e6)
                    spin.P = 30000
                    spin.Parent = part
                    
                    task.delay(0.35, function()
                        if spin and spin.Parent == part then spin:Destroy() end
                    end)
                end
                
                processed += 1
            end
        end
    end
end)

print("[Ultimate] Anchored=false 全パーツ瞬殺スクリプト 起動 - 2025/12")
