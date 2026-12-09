-- lang: Lua (Roblox), file: RobCheat.lua, target: Roblox Client (Executor), engine: Roblox 2024+
-- github raw / pastebin ready, no team check, all toggles default OFF, no-recoil added

local Players    = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInput  = game:GetService("UserInputService")
local TweenSvc   = game:GetService("TweenService")
local Workspace  = game:GetService("Workspace")
local lp         = Players.LocalPlayer
local cam        = Workspace.CurrentCamera

local Whitelist  = {}

-- PALETTE
local C = {
    bg       = Color3.fromRGB(10, 10, 14),
    surface  = Color3.fromRGB(16, 16, 22),
    raised   = Color3.fromRGB(22, 22, 32),
    border   = Color3.fromRGB(38, 38, 55),
    accent   = Color3.fromRGB(138, 43, 226),
    accentDim= Color3.fromRGB(80, 20, 140),
    danger   = Color3.fromRGB(220, 45, 45),
    text     = Color3.fromRGB(210, 210, 225),
    muted    = Color3.fromRGB(100, 100, 130),
    white    = Color3.fromRGB(255, 255, 255),
}

local function corner(p,r) local c=Instance.new("UICorner",p); c.CornerRadius=UDim.new(0,r or 6); return c end
local function stroke(p,c,t) local s=Instance.new("UIStroke",p); s.Color=c or C.border; s.Thickness=t or 1; return s end

-- GUI ROOT
local gui=Instance.new("ScreenGui")
gui.Name="rc"; gui.ResetOnSpawn=false
gui.ZIndexBehavior=Enum.ZIndexBehavior.Sibling
gui.Parent=gethui and gethui() or lp.PlayerGui

local Main=Instance.new("Frame",gui)
Main.Size=UDim2.new(0,440,0,540)
Main.Position=UDim2.new(0,60,0,60)
Main.BackgroundColor3=C.bg
Main.BorderSizePixel=0
Main.ClipsDescendants=true
corner(Main,10); stroke(Main,C.border,1)

-- TOPBAR
local Top=Instance.new("Frame",Main)
Top.Size=UDim2.new(1,0,0,38)
Top.BackgroundColor3=C.surface
Top.BorderSizePixel=0
corner(Top,10)

local Strip=Instance.new("Frame",Top)
Strip.Size=UDim2.new(0,3,1,0)
Strip.BackgroundColor3=C.accent
Strip.BorderSizePixel=0

local TitleLbl=Instance.new("TextLabel",Top)
TitleLbl.Size=UDim2.new(1,-90,1,0)
TitleLbl.Position=UDim2.new(0,14,0,0)
TitleLbl.BackgroundTransparency=1
TitleLbl.Text="rc  ·  v2"
TitleLbl.Font=Enum.Font.GothamBold
TitleLbl.TextSize=13
TitleLbl.TextColor3=C.white
TitleLbl.TextXAlignment=Enum.TextXAlignment.Left

local function TopBtn(ox,col,lbl)
    local b=Instance.new("TextButton",Top)
    b.Size=UDim2.new(0,22,0,22)
    b.Position=UDim2.new(1,ox,0.5,-11)
    b.BackgroundColor3=col; b.Text=lbl
    b.TextColor3=C.white; b.Font=Enum.Font.GothamBold
    b.TextSize=11; b.BorderSizePixel=0
    corner(b,11); return b
end
local CloseBtn=TopBtn(-28,C.danger,"✕")
local MinBtn  =TopBtn(-54,C.accentDim,"–")

-- DRAG
do
    local drag,ds,dp=false
    Top.InputBegan:Connect(function(i)
        if i.UserInputType==Enum.UserInputType.MouseButton1 then
            drag=true;ds=i.Position;dp=Main.Position
            i.Changed:Connect(function()
                if i.UserInputState==Enum.UserInputState.End then drag=false end
            end)
        end
    end)
    UserInput.InputChanged:Connect(function(i)
        if drag and i.UserInputType==Enum.UserInputType.MouseMovement then
            local d=i.Position-ds
            Main.Position=UDim2.new(dp.X.Scale,dp.X.Offset+d.X,dp.Y.Scale,dp.Y.Offset+d.Y)
        end
    end)
end

-- RESIZE
do
    local rh=Instance.new("Frame",Main)
    rh.Size=UDim2.new(0,12,0,12)
    rh.Position=UDim2.new(1,-14,1,-14)
    rh.BackgroundColor3=C.border; rh.BorderSizePixel=0
    corner(rh,3)
    local rs,rsz,on=nil,nil,false
    rh.InputBegan:Connect(function(i)
        if i.UserInputType==Enum.UserInputType.MouseButton1 then
            on=true;rs=i.Position;rsz=Main.Size
            i.Changed:Connect(function()
                if i.UserInputState==Enum.UserInputState.End then on=false end
            end)
        end
    end)
    UserInput.InputChanged:Connect(function(i)
        if on and i.UserInputType==Enum.UserInputType.MouseMovement then
            local d=i.Position-rs
            Main.Size=UDim2.new(0,math.max(320,rsz.X.Offset+d.X),0,math.max(280,rsz.Y.Offset+d.Y))
        end
    end)
end

-- TAB SYSTEM
local TabBar=Instance.new("Frame",Main)
TabBar.Size=UDim2.new(1,0,0,32)
TabBar.Position=UDim2.new(0,0,0,38)
TabBar.BackgroundColor3=C.surface; TabBar.BorderSizePixel=0
local TL=Instance.new("UIListLayout",TabBar)
TL.FillDirection=Enum.FillDirection.Horizontal
TL.SortOrder=Enum.SortOrder.LayoutOrder
TL.Padding=UDim.new(0,0)

local Sep=Instance.new("Frame",Main)
Sep.Size=UDim2.new(1,0,0,1); Sep.Position=UDim2.new(0,0,0,70)
Sep.BackgroundColor3=C.border; Sep.BorderSizePixel=0

local Content=Instance.new("Frame",Main)
Content.Size=UDim2.new(1,0,1,-72)
Content.Position=UDim2.new(0,0,0,72)
Content.BackgroundTransparency=1

local Tabs,Panels={},{}

local function MakeTab(name)
    local btn=Instance.new("TextButton",TabBar)
    btn.Size=UDim2.new(0,88,1,0)
    btn.BackgroundTransparency=1; btn.Text=name
    btn.Font=Enum.Font.GothamBold; btn.TextSize=11
    btn.TextColor3=C.muted; btn.BorderSizePixel=0

    local bar=Instance.new("Frame",btn)
    bar.Size=UDim2.new(0.7,0,0,2)
    bar.Position=UDim2.new(0.15,0,1,-2)
    bar.BackgroundColor3=C.accent; bar.BorderSizePixel=0
    bar.Visible=false; corner(bar,1)

    local scroll=Instance.new("ScrollingFrame",Content)
    scroll.Size=UDim2.new(1,0,1,0)
    scroll.BackgroundTransparency=1
    scroll.ScrollBarThickness=3
    scroll.ScrollBarImageColor3=C.accent
    scroll.CanvasSize=UDim2.new(0,0,0,0)
    scroll.AutomaticCanvasSize=Enum.AutomaticSize.Y
    scroll.Visible=false; scroll.BorderSizePixel=0

    local layout=Instance.new("UIListLayout",scroll)
    layout.SortOrder=Enum.SortOrder.LayoutOrder
    layout.Padding=UDim.new(0,4)
    local pad=Instance.new("UIPadding",scroll)
    pad.PaddingLeft=UDim.new(0,10); pad.PaddingRight=UDim.new(0,10)
    pad.PaddingTop=UDim.new(0,8)

    btn.MouseButton1Click:Connect(function()
        for n,p in pairs(Panels) do
            p.Visible=false
            Tabs[n].TextColor3=C.muted
            Tabs[n]:FindFirstChildOfClass("Frame").Visible=false
        end
        scroll.Visible=true
        btn.TextColor3=C.white
        bar.Visible=true
    end)

    Tabs[name]=btn; Panels[name]=scroll
    return scroll
end

-- WIDGETS
local function Section(parent,text)
    local f=Instance.new("Frame",parent)
    f.Size=UDim2.new(1,0,0,18); f.BackgroundTransparency=1
    local l=Instance.new("TextLabel",f)
    l.Size=UDim2.new(1,0,1,0); l.BackgroundTransparency=1
    l.Text=text:upper(); l.Font=Enum.Font.GothamBold
    l.TextSize=10; l.TextColor3=C.accent
    l.TextXAlignment=Enum.TextXAlignment.Left
    return f
end

local function Toggle(parent,text,cb)
    local row=Instance.new("Frame",parent)
    row.Size=UDim2.new(1,0,0,34)
    row.BackgroundColor3=C.raised; row.BorderSizePixel=0
    corner(row,6)

    local lbl=Instance.new("TextLabel",row)
    lbl.Size=UDim2.new(1,-50,1,0); lbl.Position=UDim2.new(0,10,0,0)
    lbl.BackgroundTransparency=1; lbl.Text=text
    lbl.Font=Enum.Font.Gotham; lbl.TextSize=12
    lbl.TextColor3=C.text; lbl.TextXAlignment=Enum.TextXAlignment.Left

    local track=Instance.new("Frame",row)
    track.Size=UDim2.new(0,34,0,16)
    track.Position=UDim2.new(1,-42,0.5,-8)
    track.BackgroundColor3=C.border; track.BorderSizePixel=0
    corner(track,8)

    local knob=Instance.new("Frame",track)
    knob.Size=UDim2.new(0,12,0,12)
    knob.Position=UDim2.new(0,2,0.5,-6)
    knob.BackgroundColor3=C.white; knob.BorderSizePixel=0
    corner(knob,6)

    local state=false
    local function upd()
        TweenSvc:Create(track,TweenInfo.new(0.12),{BackgroundColor3=state and C.accent or C.border}):Play()
        TweenSvc:Create(knob,TweenInfo.new(0.12),{Position=state and UDim2.new(1,-14,0.5,-6) or UDim2.new(0,2,0.5,-6)}):Play()
        cb(state)
    end
    row.InputBegan:Connect(function(i)
        if i.UserInputType==Enum.UserInputType.MouseButton1 then state=not state; upd() end
    end)
    return row
end

local function Slider(parent,text,min,max,default,cb)
    local row=Instance.new("Frame",parent)
    row.Size=UDim2.new(1,0,0,50)
    row.BackgroundColor3=C.raised; row.BorderSizePixel=0
    corner(row,6)

    local lbl=Instance.new("TextLabel",row)
    lbl.Size=UDim2.new(0.65,0,0,20); lbl.Position=UDim2.new(0,10,0,6)
    lbl.BackgroundTransparency=1; lbl.Text=text
    lbl.Font=Enum.Font.Gotham; lbl.TextSize=12
    lbl.TextColor3=C.text; lbl.TextXAlignment=Enum.TextXAlignment.Left

    local val=Instance.new("TextLabel",row)
    val.Size=UDim2.new(0.35,-10,0,20); val.Position=UDim2.new(0.65,0,0,6)
    val.BackgroundTransparency=1; val.Text=tostring(default)
    val.Font=Enum.Font.GothamBold; val.TextSize=12
    val.TextColor3=C.accent; val.TextXAlignment=Enum.TextXAlignment.Right

    local track=Instance.new("Frame",row)
    track.Size=UDim2.new(1,-20,0,4); track.Position=UDim2.new(0,10,0,34)
    track.BackgroundColor3=C.border; track.BorderSizePixel=0
    corner(track,2)

    local fill=Instance.new("Frame",track)
    fill.Size=UDim2.new((default-min)/(max-min),0,1,0)
    fill.BackgroundColor3=C.accent; fill.BorderSizePixel=0
    corner(fill,2)

    local function set(v)
        v=math.clamp(math.floor(v),min,max)
        fill.Size=UDim2.new((v-min)/(max-min),0,1,0)
        val.Text=tostring(v); cb(v)
    end

    local sl=false
    track.InputBegan:Connect(function(i)
        if i.UserInputType==Enum.UserInputType.MouseButton1 then sl=true end
    end)
    UserInput.InputEnded:Connect(function(i)
        if i.UserInputType==Enum.UserInputType.MouseButton1 then sl=false end
    end)
    UserInput.InputChanged:Connect(function(i)
        if sl and i.UserInputType==Enum.UserInputType.MouseMovement then
            local r=(i.Position.X-track.AbsolutePosition.X)/track.AbsoluteSize.X
            set(min+r*(max-min))
        end
    end)
    return row
end

-- PLAYER LIST (whitelist)
local function PlayerListWidget(parent)
    local container=Instance.new("Frame",parent)
    container.Size=UDim2.new(1,0,0,0)
    container.AutomaticSize=Enum.AutomaticSize.Y
    container.BackgroundColor3=C.raised; container.BorderSizePixel=0
    corner(container,6)

    local header=Instance.new("TextLabel",container)
    header.Size=UDim2.new(1,0,0,26); header.BackgroundTransparency=1
    header.Text="  players on server"
    header.Font=Enum.Font.GothamBold; header.TextSize=11
    header.TextColor3=C.muted; header.TextXAlignment=Enum.TextXAlignment.Left

    local div=Instance.new("Frame",container)
    div.Size=UDim2.new(1,0,0,1); div.Position=UDim2.new(0,0,0,26)
    div.BackgroundColor3=C.border; div.BorderSizePixel=0

    local scroll=Instance.new("ScrollingFrame",container)
    scroll.Size=UDim2.new(1,0,0,160); scroll.Position=UDim2.new(0,0,0,28)
    scroll.BackgroundTransparency=1; scroll.ScrollBarThickness=3
    scroll.ScrollBarImageColor3=C.accent
    scroll.CanvasSize=UDim2.new(0,0,0,0)
    scroll.AutomaticCanvasSize=Enum.AutomaticSize.Y
    scroll.BorderSizePixel=0

    local layout=Instance.new("UIListLayout",scroll)
    layout.SortOrder=Enum.SortOrder.LayoutOrder
    layout.Padding=UDim.new(0,2)
    local pad=Instance.new("UIPadding",scroll)
    pad.PaddingLeft=UDim.new(0,6); pad.PaddingRight=UDim.new(0,6)
    pad.PaddingTop=UDim.new(0,4)

    local rows={}
    local function Rebuild()
        for _,r in pairs(rows) do r:Destroy() end; rows={}
        for _,plr in ipairs(Players:GetPlayers()) do
            if plr==lp then continue end
            local row=Instance.new("Frame",scroll)
            row.Size=UDim2.new(1,0,0,28)
            local isWL=Whitelist[plr.Name]
            row.BackgroundColor3=isWL and Color3.fromRGB(18,28,18) or C.bg
            row.BorderSizePixel=0; corner(row,4)
            table.insert(rows,row)

            local nl=Instance.new("TextLabel",row)
            nl.Size=UDim2.new(1,-36,1,0); nl.Position=UDim2.new(0,8,0,0)
            nl.BackgroundTransparency=1
            nl.Text=isWL and plr.DisplayName.."  ✓" or plr.DisplayName
            nl.Font=Enum.Font.Gotham; nl.TextSize=12
            nl.TextColor3=isWL and Color3.fromRGB(80,220,80) or C.text
            nl.TextXAlignment=Enum.TextXAlignment.Left

            local btn=Instance.new("TextButton",row)
            btn.Size=UDim2.new(0,22,0,22)
            btn.Position=UDim2.new(1,-26,0.5,-11)
            btn.BackgroundColor3=isWL and Color3.fromRGB(40,100,40) or C.accentDim
            btn.Text=isWL and "−" or "+"
            btn.Font=Enum.Font.GothamBold; btn.TextSize=14
            btn.TextColor3=C.white; btn.BorderSizePixel=0
            corner(btn,4)
            btn.MouseButton1Click:Connect(function()
                Whitelist[plr.Name]=not Whitelist[plr.Name] or nil
                Rebuild()
            end)
        end
    end
    Rebuild()
    Players.PlayerAdded:Connect(function() task.wait(0.5); Rebuild() end)
    Players.PlayerRemoving:Connect(function() task.wait(0.1); Rebuild() end)
    return container
end

-- =============================================
--  ESP
-- =============================================
local ESPState={
    Enabled=false, Boxes=false, Names=false,
    Distance=false, Health=false, Tracers=false,
    MaxDist=1000,
    BoxColor=Color3.fromRGB(138,43,226),
    FriendColor=Color3.fromRGB(50,220,50),
}
local ESPObj={}

local function RemESP(p)
    if ESPObj[p] then
        for _,o in pairs(ESPObj[p]) do pcall(function() o:Remove() end) end
        ESPObj[p]=nil
    end
end

local function NB(c) local b=Drawing.new("Square");b.Color=c;b.Thickness=1.2;b.Filled=false;b.Visible=false;return b end
local function NL(c) local l=Drawing.new("Line");l.Color=c;l.Thickness=1;l.Visible=false;return l end
local function NT(c,s) local t=Drawing.new("Text");t.Color=c;t.Size=s or 12;t.Center=true;t.Outline=true;t.Visible=false;return t end

local function InitESP(p)
    RemESP(p)
    ESPObj[p]={
        box=NB(ESPState.BoxColor),
        name=NT(C.white,12),
        dist=NT(Color3.fromRGB(160,200,255),10),
        hbg=NB(Color3.fromRGB(0,0,0)),
        hfg=NB(Color3.fromRGB(50,220,50)),
        tracer=NL(ESPState.BoxColor),
    }
end

local function ESPTick()
    if not ESPState.Enabled then
        for _,o in pairs(ESPObj) do for _,v in pairs(o) do v.Visible=false end end
        return
    end
    for _,plr in ipairs(Players:GetPlayers()) do
        if plr==lp then continue end
        local objs=ESPObj[plr]
        if not objs then InitESP(plr);objs=ESPObj[plr] end
        local char=plr.Character
        local root=char and char:FindFirstChild("HumanoidRootPart")
        local hum=char and char:FindFirstChildOfClass("Humanoid")
        if not root or not hum or hum.Health<=0 then
            for _,o in pairs(objs) do o.Visible=false end; continue
        end
        local dist=(cam.CFrame.Position-root.Position).Magnitude
        if dist>ESPState.MaxDist then
            for _,o in pairs(objs) do o.Visible=false end; continue
        end
        local color=ESPState.BoxColor
        local rp,on=cam:WorldToViewportPoint(root.Position)
        if not on then for _,o in pairs(objs) do o.Visible=false end; continue end
        local head=char:FindFirstChild("Head")
        local hp2=head and cam:WorldToViewportPoint(head.Position+Vector3.new(0,0.7,0)) or rp
        local fp=cam:WorldToViewportPoint(root.Position-Vector3.new(0,3,0))
        local h=math.abs(hp2.Y-fp.Y); local w=h*0.5
        local cx,cy=rp.X,rp.Y
        objs.box.Color=color; objs.box.Size=Vector2.new(w,h)
        objs.box.Position=Vector2.new(cx-w/2,cy-h/2); objs.box.Visible=ESPState.Boxes
        objs.name.Text=plr.DisplayName; objs.name.Color=color
        objs.name.Position=Vector2.new(cx,cy-h/2-13); objs.name.Visible=ESPState.Names
        objs.dist.Text=string.format("%.0fm",dist)
        objs.dist.Position=Vector2.new(cx,cy+h/2+2); objs.dist.Visible=ESPState.Distance
        local hpct=hum.Health/hum.MaxHealth
        objs.hbg.Size=Vector2.new(4,h); objs.hbg.Position=Vector2.new(cx-w/2-6,cy-h/2); objs.hbg.Visible=ESPState.Health
        objs.hfg.Color=Color3.fromRGB(50+200*(1-hpct),50+170*hpct,50)
        objs.hfg.Size=Vector2.new(4,h*hpct)
        objs.hfg.Position=Vector2.new(cx-w/2-6,cy-h/2+h*(1-hpct)); objs.hfg.Visible=ESPState.Health
        local vp=cam.ViewportSize
        objs.tracer.From=Vector2.new(vp.X/2,vp.Y)
        objs.tracer.To=Vector2.new(cx,cy+h/2)
        objs.tracer.Color=color; objs.tracer.Visible=ESPState.Tracers
    end
end

Players.PlayerRemoving:Connect(RemESP)

-- =============================================
--  AIMBOT
-- =============================================
local AimState={
    Enabled=false, TriggerBot=false,
    FOV=120, Smooth=8,
    HitPart="Head", ShowFOV=false,
}

local FOVCircle=Drawing.new("Circle")
FOVCircle.Color=Color3.fromRGB(180,180,180)
FOVCircle.Thickness=1; FOVCircle.Filled=false
FOVCircle.Radius=120; FOVCircle.Visible=false

local function GetTarget()
    local center=Vector2.new(cam.ViewportSize.X/2,cam.ViewportSize.Y/2)
    local best,bd=nil,math.huge
    for _,plr in ipairs(Players:GetPlayers()) do
        if plr==lp then continue end
        if Whitelist[plr.Name] then continue end
        local char=plr.Character
        local part=char and char:FindFirstChild(AimState.HitPart)
        local hum=char and char:FindFirstChildOfClass("Humanoid")
        if not part or not hum or hum.Health<=0 then continue end
        local sp,on=cam:WorldToViewportPoint(part.Position)
        if not on then continue end
        local d=(Vector2.new(sp.X,sp.Y)-center).Magnitude
        if d<AimState.FOV and d<bd then best=part;bd=d end
    end
    return best
end

local function AimTick()
    if not AimState.Enabled then FOVCircle.Visible=false; return end
    local vp=cam.ViewportSize
    FOVCircle.Position=Vector2.new(vp.X/2,vp.Y/2)
    FOVCircle.Radius=AimState.FOV
    FOVCircle.Visible=AimState.ShowFOV
    local target=GetTarget()
    if not target then return end
    if UserInput:IsMouseButtonPressed(Enum.UserInputType.MouseButton2) then
        local goal=CFrame.new(cam.CFrame.Position,target.Position)
        cam.CFrame=cam.CFrame:Lerp(goal,1/AimState.Smooth)
    end
    if AimState.TriggerBot then
        local vp2=cam.ViewportSize
        local ray=cam:ScreenPointToRay(vp2.X/2,vp2.Y/2)
        local rp=RaycastParams.new()
        rp.FilterDescendantsInstances={lp.Character}
        rp.FilterType=Enum.RaycastFilterType.Exclude
        local res=Workspace:Raycast(ray.Origin,ray.Direction*1500,rp)
        if res and res.Instance then
            local hc=res.Instance:FindFirstAncestorOfClass("Model")
            local hp=hc and Players:GetPlayerFromCharacter(hc)
            if hp and hp~=lp and not Whitelist[hp.Name] then
                local tool=lp.Character and lp.Character:FindFirstChildOfClass("Tool")
                local fire=tool and (tool:FindFirstChild("RemoteEvent") or tool:FindFirstChild("RemoteFunction"))
                if fire then pcall(function() fire:FireServer() end) end
            end
        end
    end
end

-- =============================================
--  MOVEMENT
-- =============================================
local MoveState={Speed=false,SpeedVal=24,FlyOn=false,NoclipOn=false,InfJump=false}
local noclipConn,infJumpConn

local function SetFly(on)
    local char=lp.Character
    local root=char and char:FindFirstChild("HumanoidRootPart")
    local hum=char and char:FindFirstChildOfClass("Humanoid")
    if not root or not hum then return end
    if on then
        hum.PlatformStand=true
        local bg=Instance.new("BodyGyro",root); bg.Name="FlyG"
        bg.MaxTorque=Vector3.new(1e9,1e9,1e9); bg.P=1e4
        local bv=Instance.new("BodyVelocity",root); bv.Name="FlyV"
        bv.MaxForce=Vector3.new(1e9,1e9,1e9); bv.Velocity=Vector3.zero
        RunService.RenderStepped:Connect(function()
            if not MoveState.FlyOn then return end
            local d=Vector3.zero
            if UserInput:IsKeyDown(Enum.KeyCode.W) then d=d+cam.CFrame.LookVector end
            if UserInput:IsKeyDown(Enum.KeyCode.S) then d=d-cam.CFrame.LookVector end
            if UserInput:IsKeyDown(Enum.KeyCode.A) then d=d-cam.CFrame.RightVector end
            if UserInput:IsKeyDown(Enum.KeyCode.D) then d=d+cam.CFrame.RightVector end
            if UserInput:IsKeyDown(Enum.KeyCode.Space) then d=d+Vector3.yAxis end
            if UserInput:IsKeyDown(Enum.KeyCode.LeftControl) then d=d-Vector3.yAxis end
            bv.Velocity=d.Magnitude>0 and d.Unit*60 or Vector3.zero
            bg.CFrame=cam.CFrame
        end)
    else
        hum.PlatformStand=false
        for _,o in ipairs(root:GetChildren()) do
            if o.Name=="FlyG" or o.Name=="FlyV" then o:Destroy() end
        end
    end
end

local function SetNoclip(on)
    if on then
        noclipConn=RunService.Stepped:Connect(function()
            if not MoveState.NoclipOn then return end
            local char=lp.Character; if not char then return end
            for _,p in ipairs(char:GetDescendants()) do
                if p:IsA("BasePart") then p.CanCollide=false end
            end
        end)
    else
        if noclipConn then noclipConn:Disconnect(); noclipConn=nil end
        local char=lp.Character; if not char then return end
        for _,p in ipairs(char:GetDescendants()) do
            if p:IsA("BasePart") then p.CanCollide=true end
        end
    end
end

local function SetInfJump(on)
    local hum=lp.Character and lp.Character:FindFirstChildOfClass("Humanoid")
    if not hum then return end
    if on then
        infJumpConn=hum.StateChanged:Connect(function(_,new)
            if new==Enum.HumanoidStateType.Jumping then
                task.wait(0.1); hum:ChangeState(Enum.HumanoidStateType.Jumping)
            end
        end)
    else
        if infJumpConn then infJumpConn:Disconnect(); infJumpConn=nil end
    end
end

-- =============================================
--  NO RECOIL
-- =============================================
local RecoilState={Enabled=false,Strength=1}
local lastCamCF=nil

local function NoRecoilTick()
    if not RecoilState.Enabled then lastCamCF=nil; return end
    if UserInput:IsMouseButtonPressed(Enum.UserInputType.MouseButton1) then
        if lastCamCF then
            local curX,curY,curZ=cam.CFrame:ToOrientation()
            local lastX,lastY,lastZ=lastCamCF:ToOrientation()
            local dPitch=curX-lastX
            if dPitch<0 then
                cam.CFrame=CFrame.new(cam.CFrame.Position)*
                    CFrame.fromOrientation(curX-dPitch*RecoilState.Strength,curY,curZ)
            end
        end
    end
    lastCamCF=cam.CFrame
end

-- =============================================
--  WORLD
-- =============================================
local WorldState={Fullbright=false,ShowFPS=false}
local fpsLbl

local function SetFullbright(on)
    local L=game:GetService("Lighting")
    if on then
        L.Brightness=2; L.ClockTime=14; L.FogEnd=1e9
        L.GlobalShadows=false
        L.Ambient=Color3.fromRGB(255,255,255)
        L.OutdoorAmbient=Color3.fromRGB(255,255,255)
    else
        L.Brightness=1; L.ClockTime=14; L.GlobalShadows=true
        L.Ambient=Color3.fromRGB(127,127,127)
        L.OutdoorAmbient=Color3.fromRGB(127,127,127)
    end
end

-- =============================================
--  BUILD TABS
-- =============================================
local tESP    = MakeTab("ESP")
local tAimbot = MakeTab("Aimbot")
local tMove   = MakeTab("Move")
local tWorld  = MakeTab("World")
local tMisc   = MakeTab("Misc")

Tabs["ESP"].TextColor3=C.white
Tabs["ESP"]:FindFirstChildOfClass("Frame").Visible=true
Panels["ESP"].Visible=true

-- ESP TAB
Section(tESP,"visibility")
Toggle(tESP,"ESP",          function(v) ESPState.Enabled=v end)
Toggle(tESP,"Boxes",        function(v) ESPState.Boxes=v end)
Toggle(tESP,"Names",        function(v) ESPState.Names=v end)
Toggle(tESP,"Distance",     function(v) ESPState.Distance=v end)
Toggle(tESP,"Health Bars",  function(v) ESPState.Health=v end)
Toggle(tESP,"Tracers",      function(v) ESPState.Tracers=v end)
Section(tESP,"filters")
Slider(tESP,"Max Distance",50,2000,1000,function(v) ESPState.MaxDist=v end)

-- AIMBOT TAB
Section(tAimbot,"core")
Toggle(tAimbot,"Aimbot  (RMB)",  function(v) AimState.Enabled=v; FOVCircle.Visible=v and AimState.ShowFOV end)
Toggle(tAimbot,"Triggerbot",     function(v) AimState.TriggerBot=v end)
Toggle(tAimbot,"Show FOV",       function(v) AimState.ShowFOV=v; FOVCircle.Visible=v and AimState.Enabled end)
Section(tAimbot,"settings")
Slider(tAimbot,"FOV Radius",20,400,120,function(v) AimState.FOV=v end)
Slider(tAimbot,"Smoothness",1,30,8,   function(v) AimState.Smooth=v end)
Section(tAimbot,"whitelist  —  + = skip")
PlayerListWidget(tAimbot)

-- MOVE TAB
Section(tMove,"ground")
Toggle(tMove,"Speed",function(v)
    MoveState.Speed=v
    if not v then
        local h=lp.Character and lp.Character:FindFirstChildOfClass("Humanoid")
        if h then h.WalkSpeed=16 end
    end
end)
Slider(tMove,"Walk Speed",8,120,24,function(v)
    MoveState.SpeedVal=v
    if MoveState.Speed then
        local h=lp.Character and lp.Character:FindFirstChildOfClass("Humanoid")
        if h then h.WalkSpeed=v end
    end
end)
Toggle(tMove,"Noclip",   function(v) MoveState.NoclipOn=v; SetNoclip(v) end)
Toggle(tMove,"Inf Jump", function(v) MoveState.InfJump=v; SetInfJump(v) end)
Section(tMove,"recoil")
Toggle(tMove,"No Recoil",function(v) RecoilState.Enabled=v end)
Slider(tMove,"Recoil Strength",0,200,100,function(v) RecoilState.Strength=v/100 end)
Section(tMove,"air")
Toggle(tMove,"Fly  (WASD + Space/Ctrl)", function(v) MoveState.FlyOn=v; SetFly(v) end)

-- WORLD TAB
Section(tWorld,"visual")
Toggle(tWorld,"Fullbright",function(v) WorldState.Fullbright=v; SetFullbright(v) end)
Toggle(tWorld,"FPS Counter",function(v)
    WorldState.ShowFPS=v
    if v then
        if not fpsLbl then
            fpsLbl=Drawing.new("Text")
            fpsLbl.Color=C.accent; fpsLbl.Size=13
            fpsLbl.Position=Vector2.new(8,8); fpsLbl.Outline=true
        end
        fpsLbl.Visible=true
    else
        if fpsLbl then fpsLbl.Visible=false end
    end
end)

-- MISC TAB
Section(tMisc,"utility")
Toggle(tMisc,"Anti-AFK",function(v)
    if v then
        lp.Idled:Connect(function()
            lp:Move(Vector3.new(0,0,1),false)
            task.wait(0.1)
            lp:Move(Vector3.new(0,0,-1),false)
        end)
    end
end)

-- =============================================
--  CLOSE / MINIMIZE
-- =============================================
local mini=false
CloseBtn.MouseButton1Click:Connect(function()
    gui:Destroy(); FOVCircle:Remove()
    for p in pairs(ESPObj) do RemESP(p) end
    if fpsLbl then fpsLbl:Remove() end
end)
MinBtn.MouseButton1Click:Connect(function()
    mini=not mini
    TweenSvc:Create(Main,TweenInfo.new(0.18),{
        Size=mini and UDim2.new(0,440,0,38) or UDim2.new(0,440,0,540)
    }):Play()
    Content.Visible=not mini; TabBar.Visible=not mini
end)

-- =============================================
--  MAIN LOOP
-- =============================================
local ft,fc=0,0
RunService.RenderStepped:Connect(function(dt)
    ESPTick(); AimTick(); NoRecoilTick()
    if MoveState.Speed then
        local h=lp.Character and lp.Character:FindFirstChildOfClass("Humanoid")
        if h then h.WalkSpeed=MoveState.SpeedVal end
    end
    if WorldState.ShowFPS and fpsLbl then
        fc=fc+1; ft=ft+dt
        if ft>=0.5 then
            fpsLbl.Text=string.format("fps  %d",math.floor(fc/ft))
            fc=0; ft=0
        end
    end
end)

for _,p in ipairs(Players:GetPlayers()) do if p~=lp then InitESP(p) end end
Players.PlayerAdded:Connect(function(p) if p~=lp then InitESP(p) end end)
Players.PlayerRemoving:Connect(RemESP)
