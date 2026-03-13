# Thudiemrena_failux
loadstring(game:HttpGet("https://raw.githubusercontent.com/USERNAME/REPO/main/thudiemrena.lua"))()
-- [[ @THUDIEMRENA V16.12 - ULTIMATE FIX - BY MO KI MA ]] --
local lp = game.Players.LocalPlayer
local RS = game:GetService("RunService")
local TS = game:GetService("TweenService")
local UIS = game:GetService("UserInputService")
local Camera = workspace.CurrentCamera

-- Xóa GUI cũ để tránh chồng chéo
local old = lp.PlayerGui:FindFirstChild("TDR_Ultimate")
if old then old:Destroy() end

local MainGui = Instance.new("ScreenGui", lp.PlayerGui)
MainGui.Name = "TDR_Ultimate"; MainGui.ResetOnSpawn = false

local St = {Spd = false, Jmp = false, Esp = false, Air = false, Aura = false, Zoom = false, Orbit = false}

---------------------------------------------------------
-- 8. HIỆU ỨNG CHỮ "@thudiemrena" BAY
---------------------------------------------------------
local function PlayWelcome()
    local Welcome = Instance.new("TextLabel", MainGui)
    Welcome.Size = UDim2.new(0, 300, 0, 50)
    Welcome.Position = UDim2.new(-0.5, 0, 0.4, 0)
    Welcome.Text = "@thudiemrena"; Welcome.TextColor3 = Color3.fromRGB(0, 255, 0)
    Welcome.Font = "Code"; Welcome.TextSize = 40; Welcome.BackgroundTransparency = 1
    Welcome.ZIndex = 300

    local tweenIn = TS:Create(Welcome, TweenInfo.new(1, Enum.EasingStyle.Back, Enum.EasingDirection.Out), {Position = UDim2.new(0.5, -150, 0.4, 0)})
    local tweenOut = TS:Create(Welcome, TweenInfo.new(1, Enum.EasingStyle.Back, Enum.EasingDirection.In), {Position = UDim2.new(-0.5, 0, 0.4, 0)})

    tweenIn:Play()
    tweenIn.Completed:Connect(function()
        task.wait(1)
        tweenOut:Play()
        tweenOut.Completed:Connect(function() Welcome:Destroy() end)
    end)
end

---------------------------------------------------------
-- 1. [LOADING SYSTEM]
---------------------------------------------------------
local Intro = Instance.new("Frame", MainGui)
Intro.Size = UDim2.new(1, 0, 1, 0); Intro.BackgroundColor3 = Color3.fromRGB(0,0,0); Intro.BackgroundTransparency = 0.5; Intro.ZIndex = 100

local LoadBox = Instance.new("Frame", Intro)
LoadBox.Size = UDim2.new(0, 320, 0, 80); LoadBox.Position = UDim2.new(0.3, -160, 0.5, -40); LoadBox.BackgroundTransparency = 1

local FChar = Instance.new("TextLabel", LoadBox)
FChar.Text = "F"; FChar.Size = UDim2.new(0, 50, 0, 50); FChar.Position = UDim2.new(0, 0, 0.5, -25); FChar.TextColor3 = Color3.fromRGB(255, 255, 255); FChar.TextSize = 50; FChar.Font = "SourceSansBold"; FChar.BackgroundTransparency = 1

local InfoT = Instance.new("TextLabel", LoadBox)
InfoT.Text = "[menu failuxu v16.12 by gemini]"; InfoT.Position = UDim2.new(0, 55, 0.5, -25); InfoT.TextColor3 = Color3.fromRGB(0, 255, 0); InfoT.TextSize = 14; InfoT.Font = "Code"; InfoT.BackgroundTransparency = 1; InfoT.Size = UDim2.new(0,250,0,20); InfoT.TextXAlignment = "Left"

local Bar = Instance.new("Frame", LoadBox); Bar.Size = UDim2.new(0, 250, 0, 4); Bar.Position = UDim2.new(0, 55, 0.5, 5); Bar.BackgroundColor3 = Color3.fromRGB(50,50,50); Bar.BorderSizePixel = 0
local Fill = Instance.new("Frame", Bar); Fill.Size = UDim2.new(0, 0, 1, 0); Fill.BackgroundColor3 = Color3.fromRGB(0, 255, 0); Fill.BorderSizePixel = 0

---------------------------------------------------------
-- 2. [MENU Flx]
---------------------------------------------------------
local Tog = Instance.new("TextButton", MainGui); Tog.Size = UDim2.new(0, 45, 0, 45); Tog.Position = UDim2.new(0, 80, 0, 10); Tog.Text = "Flx"; Tog.BackgroundColor3 = Color3.fromRGB(0,0,0); Tog.TextColor3 = Color3.fromRGB(0,255,0); Tog.Visible = false; Instance.new("UICorner", Tog).CornerRadius = UDim.new(1,0); Instance.new("UIStroke", Tog).Color = Color3.fromRGB(0,255,0)
local Main = Instance.new("Frame", MainGui); Main.Size = UDim2.new(0, 260, 0, 320); Main.Position = UDim2.new(0.5, -130, 0.5, -160); Main.BackgroundColor3 = Color3.fromRGB(15,15,15); Main.Visible = false; Instance.new("UICorner", Main); Instance.new("UIStroke", Main).Color = Color3.fromRGB(0, 255, 0)
local Scroll = Instance.new("ScrollingFrame", Main); Scroll.Size = UDim2.new(1, -20, 1, -40); Scroll.Position = UDim2.new(0, 10, 0, 35); Scroll.BackgroundTransparency = 1; Scroll.ScrollBarThickness = 0; Instance.new("UIListLayout", Scroll).Padding = UDim.new(0, 5)

local function Add(txt, fn)
    local b = Instance.new("TextButton", Scroll); b.Text = txt.." [OFF]"; b.Size = UDim2.new(1, 0, 0, 38); b.BackgroundColor3 = Color3.fromRGB(30,30,30); b.TextColor3 = Color3.fromRGB(255,255,255); b.Font = "SourceSansBold"; Instance.new("UICorner", b)
    local state = false; b.MouseButton1Click:Connect(function() state = not state; b.Text = state and txt.." [ON]" or txt.." [OFF]"; b.TextColor3 = state and Color3.fromRGB(0, 255, 0) or Color3.fromRGB(255, 255, 255); fn(state) end)
end

local Aura = Instance.new("Frame", MainGui); Aura.Size = UDim2.new(0, 30, 0, 350); Aura.Position = UDim2.new(1, -45, 0.5, -175); Aura.BackgroundTransparency = 1; Aura.Visible = false
local function L(x) local b = Instance.new("Frame", Aura); b.Size = UDim2.new(0, 4, 1, 0); b.Position = UDim2.new(x, 0, 0, 0); b.BackgroundColor3 = Color3.fromRGB(0, 255, 0); b.BorderSizePixel = 0 end
L(0); L(0.9); local AT = Instance.new("TextLabel", Aura); AT.Text = "M\nE\nN\nU\n\nF\nA\nI\nL\nU\nX\nU\n\nV\n1\n6\n.\n1\n2"; AT.Size = UDim2.new(1,0,1,0); AT.TextColor3 = Color3.fromRGB(0,255,0); AT.Font = "SourceSansBold"; AT.TextSize = 13; AT.BackgroundTransparency = 1

Add("3. Speed (100)", function(v) St.Spd = v end)
Add("4. Infinite Jump", function(v) St.Jmp = v end)
Add("5. Aura Script", function(v) Aura.Visible = v end)
Add("6. ESP Tracer", function(v) St.Esp = v end)
Add("7. Ultra Zoom", function(v) St.Zoom = v end)
Add("Air Walk", function(v) St.Air = v end)

---------------------------------------------------------
-- CORE LOGIC
---------------------------------------------------------
local EspF = Instance.new("Folder", MainGui)
local AirP = Instance.new("Part"); AirP.Size = Vector3.new(7, 0.5, 7); AirP.Anchored = true; AirP.Transparency = 1; AirP.CanCollide = true

UIS.JumpRequest:Connect(function() if St.Jmp and lp.Character then lp.Character.Humanoid:ChangeState("Jumping") end end)

RS.Heartbeat:Connect(function()
    pcall(function()
        local c = lp.Character
        if c and c:FindFirstChild("Humanoid") then
            c.Humanoid.WalkSpeed = St.Spd and 100 or 16
            Camera.FieldOfView = St.Zoom and 120 or 70
            if St.Air then AirP.Parent = workspace; AirP.CFrame = c.HumanoidRootPart.CFrame * CFrame.new(0,-3.5,0) else AirP.Parent = nil end
        end
        
        EspF:ClearAllChildren()
        if St.Esp then
            local CenterTop = Vector2.new(Camera.ViewportSize.X / 2, 0)
            for _, p in pairs(game.Players:GetPlayers()) do
                if p ~= lp and p.Character and p.Character:FindFirstChild("Head") and p.Character:FindFirstChild("Humanoid") then
                    local h = p.Character.Head
                    local pos, vis = Camera:WorldToViewportPoint(h.Position)
                    if vis then
                        local TargetPos = Vector2.new(pos.X, pos.Y)
                        local Diff = TargetPos - CenterTop
                        local Dist = Diff.Magnitude
                        local Line = Instance.new("Frame", EspF)
                        Line.BackgroundColor3 = Color3.fromRGB(0, 255, 0); Line.BorderSizePixel = 0
                        Line.Size = UDim2.new(0, Dist, 0, 1)
                        Line.Position = UDim2.new(0, (CenterTop.X + TargetPos.X) / 2, 0, (CenterTop.Y + TargetPos.Y) / 2)
                        Line.AnchorPoint = Vector2.new(0.5, 0.5)
                        Line.Rotation = math.deg(math.atan2(Diff.Y, Diff.X))
                        
                        local t = Instance.new("TextLabel", EspF)
                        t.Text = "[name]:"..p.Name.."||[health]:"..math.floor(p.Character.Humanoid.Health)
                        t.TextColor3 = Color3.fromRGB(0, 255, 0); t.Size = UDim2.new(0, 200, 0, 20)
                        t.Position = UDim2.new(0, pos.X-100, 0, pos.Y-40)
                        t.BackgroundTransparency = 1; t.Font = "SourceSansBold"; t.TextSize = 13
                    end
                end
            end
        end
    end)
end)

PlayWelcome()
TS:Create(Fill, TweenInfo.new(3), {Size = UDim2.new(1, 0, 1, 0)}):Play()
task.delay(3.5, function() Intro:Destroy(); Tog.Visible = true end)

Tog.MouseButton1Click:Connect(function() 
    Main.Visible = not Main.Visible 
    if Main.Visible then PlayWelcome() end
end)

---------------------------------------------------------
-- PHẦN THÊM VÀO: INVISIBLE SKY & NOCLIP
---------------------------------------------------------
Add("Invisible Sky", function(v)
    if lp.Character and lp.Character:FindFirstChild("Humanoid") then
        lp.Character.Humanoid.HipHeight = v and 30 or 0
    end
end)

local NocConn
Add("Noclip", function(v)
    if v then
        NocConn = RS.Stepped:Connect(function()
            if lp.Character then
                for _, part in pairs(lp.Character:GetDescendants()) do
                    if part:IsA("BasePart") then part.CanCollide = false end
                end
            end
        end)
    else
        if NocConn then NocConn:Disconnect() end
    end
end)

---------------------------------------------------------
-- LOGIC GHIM MỤC TIÊU CHO AUTO ORBIT (FIXED BY MO KI MA)
---------------------------------------------------------
local orbitTarget = nil
local orbitAngle = 0
local radius, speed, height = 8, 0.1, 3

local function getClosest()
    local target, dist = nil, math.huge
    for _, v in pairs(game.Players:GetPlayers()) do
        if v ~= lp and v.Character and v.Character:FindFirstChild("HumanoidRootPart") then
            local d = (v.Character.HumanoidRootPart.Position - lp.Character.HumanoidRootPart.Position).Magnitude
            if d < dist then dist = d; target = v end
        end
    end
    return target
end

Add("Auto Orbit Nearby", function(v)
    St.Orbit = v
    if v then
        orbitTarget = getClosest() -- Khi bật, chốt mục tiêu gần nhất luôn
    else
        orbitTarget = nil -- Khi tắt, reset mục tiêu
        orbitAngle = 0
    end
end)

RS.Heartbeat:Connect(function()
    if St.Orbit and orbitTarget then
        if orbitTarget.Character and orbitTarget.Character:FindFirstChild("HumanoidRootPart") and lp.Character:FindFirstChild("HumanoidRootPart") then
            orbitAngle = orbitAngle + speed
            local targetPos = orbitTarget.Character.HumanoidRootPart.Position
            local offset = Vector3.new(math.cos(orbitAngle) * radius, height, math.sin(orbitAngle) * radius)
            lp.Character.HumanoidRootPart.CFrame = CFrame.new(targetPos + offset, targetPos)
        end
    end
end)
