이 튜토리얼에서는 마인크래프트 내에서의 서버-클라이언트의 간단한 구조와, 이에 맞춰 코드를 짜는 방법에 대해 다룹니다.

기준 버전은 1.16입니다.


# 문제
제대로 된 코드를 알기 위해서는 먼저 잘못된 코드가 무엇인지 또한 알아야 합니다. 이해를 돕기 위해 간단한 블럭을 하나 만들어봅시다: 이름하여 _무지개 분수!_

![concept](https://raw.githubusercontent.com/Tictim/Syncing-TileEntity/master/docs/concept.png)

무지개 분수는 액체가 담긴 모양의 단일 블럭입니다. 액체의 색은 일정 주기마다 무작위 RGB 색으로 변합니다.
염료로 색을 입힐 수 있는 아이템으로 상호작용할 시, 무지개 분수는 현재 분수의 색으로 아이템을 색칠합니다.

간단한 디자인인 만큼 구현 또한 그렇게 어렵지 않습니다. 분수에 다음과 같은 타일엔티티를 사용하여 RGB 색을 지정하고 업데이트할 수 있습니다.
```java
public class RainbowFountainTileEntity extends TileEntity implements ITickableTileEntity{
    private static final Random RNG = new Random();

    private int color = 0xFFFFFF;

    public RainbowFountainTileEntity(){
        super(Contents.RAINBOW_FOUNTAIN_TE.get());
    }

    public int getColor(){
        return color;
    }

    @Override public void tick(){
        if(world.getGameTime()%20==0){
            color = RNG.nextInt(0x1000000);
        }
    }
}
```
그리고 블럭에 다음 메소드를 오버라이드시켜 아이템 상호작용을 핸들링하도록 합니다.
```java
@Override public ActionResultType onBlockActivated(
        BlockState state, World world, BlockPos pos, PlayerEntity player, Hand hand, BlockRayTraceResult hit
){
    TileEntity te = world.getTileEntity(pos);
    if(te instanceof RainbowFountainTileEntity){
        RainbowFountainTileEntity rainbowFountain = ((RainbowFountainTileEntity)te);
        ItemStack stack = player.getHeldItem(hand);
        if(!stack.isEmpty()&&stack.getItem() instanceof IDyeableArmorItem){
            IDyeableArmorItem i = (IDyeableArmorItem)stack.getItem();
            i.setColor(stack, rainbowFountain.getColor());
        }
    }
    return ActionResultType.SUCCESS;
}
```
간단하네요! 강좌 끝!

...일까요? 한 번 봅시다...

![rainbow fountain](https://raw.githubusercontent.com/Tictim/Syncing-TileEntity/master/docs/rainbow-fountain.gif)

색이 입혀지기는 하니 완전히 망가져 있는 것은 아니지만, 적어도 완성까지는 시간이 좀 걸릴 것 같군요. 위 예제는 큰 오류를 하나 가지고 있습니다. 조금 시간을 들여 조사한다면 한 개를 더 발견하게 될 겁니다.

첫 번째 오류는 사진에서 보이듯이 **분수의 색과 실제 입혀지는 색이 전혀 일치하지 않는다**는 것입니다. 코드상에서는 분명 타일엔티티의 색을 그대로 가져왔는데, 어떻게 된 일일까요?
퀵슬롯 UI를 자세히 보시면 색이 빠르게 두 번 입혀지는 것을 보실 수 있습니다. print문을 도배해서 디버깅해 보면 이는 분명해지는데, 색이 입혀지는 코드가 두 번 호출되는 것을 보실 수 있습니다. 색을 입히는 코드뿐만이 아닙니다. 타일엔티티 내부 업데이트 또한 두 번 호출됩니다.

두 번째 오류는 사진에서는 보이지 않지만, 나갔다 들어오거나, 아이템을 어딘가로 옮기거나, 바닥으로 던지거나 하는 등 상호작용을 하면 가끔 아이템의 색깔이... *바뀝니다.* 오싹하군요. 귀신의 소행일까요? 글쎄요 :)

개인적인 경험으로, 이런 식으로 절대 일어나서는 아니 될 것 같은 오류를 마주하게 된다면, 보통 원인은 기본적인 시스템에 대한 이해 부족에서 발생한 것으로 드러나게 됩니다. 여기서 여러분이 놓치고 있는 기본적인 시스템은... **서버**와 **클라이언트**의 상호관계입니다.

# 서버와 클라이언트

당신은 지금까지 속고 있었습니다. 타일엔티티는 한 개가 아니었습니다. 월드에 설치된 타일도, 당신 손에 드들려 있었던 패러세일도, 여러분들 플레이어조차도 한 개가 아니었습니다. 사실, 월드 자체가 한 개가 아니었습니다. **세계는 두 개 존재했습니다.**

무슨 말인지 모르시겠다는 눈빛이 여기까지 전해지는군요. 그런 여러분에게는 몇 장의 사진이 도움이 될 것 같네요... 그래서 준비했습니다. 인류 역사상 아래 <모나리자>와 <아들을 잡아먹는 사투르누스> 다음으로 위대한 걸작을!

![server and client](https://raw.githubusercontent.com/Tictim/Syncing-TileEntity/master/docs/server-client.png)

_(주의: 매우 단순화된 이미지!)_

마인크래프트는 서버와 월드별로 각각 월드를 만들어 동작시킵니다. 여기서 **서버 사이드 월드는 실제 월드**, **클라이언트 사이드 월드는 가상 월드Remote World**가 됩니다. 직역하면 "원격 월드"가 되겠지만, 개인적으로 굉장히 바보같이 들리기 때문에 이 강좌에서는 "가상 월드"라는 말을 사용하겠습니다.

위에서 발생한 오류는 싱글플레이어에서 일어나니, 서버-클라이언트 구조와는 관계가 없는게 아니냐고요? 관계 있고 말고요. 왜냐하면 **클라이언트도 예외가 아니기 때문이죠!**

!["server" and client](https://raw.githubusercontent.com/Tictim/Syncing-TileEntity/master/docs/server-client-2.png)

_(주의: 매우 단순화된 이미지!!!!!)_

하, 이건 예상하지 못했겠죠! 이미 알고 계셨다구요? 조용히 하세요. 중요한 점은, **당신이 싱글플레이어에 있던 아니던간에, 여러분은 두 개의 세상에 살고 있다는 겁니다.** 자, 그러면 두 월드가 어떠한 동작을 수행하는지에 대해 알아보도록 합시다.

**실제 월드**는 여러분이 상상하는 월드의 역할, 즉 청크를 로딩하고 블럭과 엔티티를 업데이트하는 역할을 수행합니다. 유저 인풋은 클라이언트에게서 패킷을 통해 전달받게 됩니다. 동시에 여러 차원이 접근될 경우 서버에는 여러 실제 월드가 로딩되고 언로딩되는 등 생성/삭제될 수 있지만, 오버월드만은 안에서 유저 등의 인터랙션이 없어도 언로딩되지 않습니다.

**가상 월드**는 약간 다른 역할을 수행합니다. 가상 월드는 상주하는 클라이언트의 플레이어가 볼 수 있는 데이터와 렌더링 등을 위한 추가 데이터를 가집니다. 가상 월드는 실제 월드처럼 엔티티와 타일엔티티 등의 객체를 생성하여 실제 월드와 비슷한 업데이트 사이클을 돌립니다. 따라서 엔티티/타일엔티티 등의 객체는 클라이언트 환경에서도 업데이트 메소드를 호출받게 됩니다.

*하지만 가상 월드의 데이터는 완전하지 않으며, 여러 정보가 생략된 채로 존재합니다.* 예를 들어, 가상 월드는 블럭마다 타일엔티티를 생성하지만, 타일엔티티 내부의 데이터는 동기화되지 않습니다. 가상 월드의 객체는 Capability를 부여받지만, Capability가 가지는 데이터는 동기화되지 않습니다.

우리들의 무지개 분수에 무슨 일이 일어났는지 이제 느낌이 오지 않나요? 아직 촉이 잘 오지 않는 분들은 다음 이미지를 보세요!

![desync](https://raw.githubusercontent.com/Tictim/Syncing-TileEntity/master/docs/desync.png)

서버의 무지개 분수는 매 20틱마다 무작위로 색을 바꿉니다. 그리고 클라이언트의 무지개 분수도 매 20틱마다 무작위로 색을 바꿉니다. 클라이언트가 고른 무작위 색은 서버의 색과는 속눈썹 둘레만큼의 관계도 없을 뿐더러, 만일 서버의 tps에 변동이 생길 경우 타이밍마저 어긋나게 됩니다. _(뭐, tps 변동이 없어도 그렇게 정확한 것은 아니었습니다만)_ 렌더링은 가상 월드 환경에서만 이루어지기 때문에, 우리는 서버의 무지개 분수를 볼 수 없습니다. 이 상태에서 분수와 상호작용하게 된다면...

이제 우리는 이전의 코드에서 놓친 부분에 대해 알았습니다. 하지만 저것들을 어떻게 고쳐야 할까요? 간결하게 말한다면, **서버와 클라이언트 간의 정보를 맞춰 주어야 합니다.** 이를 위해 다른 상황이었다면 서버와 클라이언트 간 통신을 담당하는 패킷을 정의해야 하겠지만, 다행히도 타일엔티티는 정보를 전송하는 자체 수단을 가지고 있습니다. 자세한 것들은 다음 챕터에서 계속되니 너무 조급해하지 마세요.

# 구현

![sync](https://raw.githubusercontent.com/Tictim/Syncing-TileEntity/master/docs/sync.png)

우리가 고쳐야 하는 부분은 두 가지입니다.

1. **타일엔티티의 정보를 계산하거나 외부와 상호작용하는 코드는 서버에서만 작동해야 합니다.**
2. **서버의 객체에서 변경된 정보는 클라이언트로 전송되어야 합니다.**

첫 번째부터 차근차근 가 봅시다!

## 사이드에 따른 작업 제한

서버에서만 작동하는 코드를 만들기 위해서는 먼저 서버와 클라이언트를 구분해야 합니다. 다행히도 월드는 이 작업을 누워서 죽 먹기 급으로 쉽게 만들어 주는 boolean 필드가 있습니다.
```java
boolean isRemote = world.isRemote;
```
`isRemote`는, 이름만 봐도 아시겠지만, 가상 월드Remote World의 경우 `true`를, 실제 월드의 경우 `false`를 가집니다. 이 간단한 필드를 체크해주기만 하면 클라이언트, 혹은 서버 중 한 곳에서의 동작을 제어할 수 있습니다. 이 메소드를 우리의 타일엔티티의 `tick` 메소드에 적용시키면 다음과 같이 됩니다.
```java
@Override public void tick(){
    if(!world.isRemote&&world.getGameTime()%20==0){ // 새 코드, isRemote가 false일 때만 작업 수행
        color = RNG.nextInt(0x1000000);
    }
}
```
그리고 아이템과 상호작용하는 코드도 잊지 맙시다. 어차피 아이템의 정보는 클라이언트로 전송해주면 되니, 굳이 클라이언트 측에서 정보를 손댈 이유는 없습니다.
```java
@Override public ActionResultType onBlockActivated(
        BlockState state, World world, BlockPos pos, PlayerEntity player, Hand hand, BlockRayTraceResult hit
){
    if(!world.isRemote){ // 새 코드, isRemote가 false일 때만 작업 수행
        TileEntity te = world.getTileEntity(pos);
        if(te instanceof RainbowFountainTileEntity){
            RainbowFountainTileEntity rainbowFountain = ((RainbowFountainTileEntity)te);
            ItemStack stack = player.getHeldItem(hand);
            if(!stack.isEmpty()&&stack.getItem() instanceof IDyeableArmorItem){
                IDyeableArmorItem i = (IDyeableArmorItem)stack.getItem();
                i.setColor(stack, rainbowFountain.getColor());
            }
        }
    }
    return ActionResultType.SUCCESS;
}
```

## 타일엔티티 정보 전송

드디어 우리는 멍청한 그림판 낙서와 함께하는 장난감 타일엔티티 이야기의 하이라이트에 접어들었습니다. 이제 **서버의 타일엔티티의 정보를 클라이언트로 전송시키는 방법**에 대해 배울 시간입니다. 빠르게 끝내버리죠!

타일엔티티 정보 전송을 담당하는 메소드는 타일엔티티에 있습니다. **두 종류나** 있습니다. 똑같은 것은 아니고 둘 다 다른 상황에서 사용됩니다. 하나 동일한 점은 둘 다 NBT 오브젝트를 기반으로 자료를 전송한다는 것입니다.

* `getUpdateTag`와 `handleUpdateTag`는 청크의 로딩 등의 상황에서 **자동으로 전송**되는 정보로, 타일엔티티의 ID, 좌표, Capability 데이터 등과 같은 내부 정보를 가지고 있습니다. 이 정보는 다른 여러 타입의 타일엔티티 정보와 함께 묶여 한 패킷으로 전송됩니다.
* `getUpdatePacket`과 `onDataPacket`은 **원하는 타이밍을 정하여** 보낼 수 있으며, 보내는 정보는 `CompoundNBT` 타입인 한 자유롭게 넣을 수 있습니다. 이 데이터는 타일엔티티마다 별개의 패킷으로 전송됩니다.

위 두 개(네 개?)의 메소드들은 둘 중에 고를 수 있는 옵션이나 같은 문제를 해결하는 서로 다른 옵션이 아닌, 상호 관계에 있는 기능들입니다. 타일엔티티 싱크를 구현할 때에도 위 둘을 모두 구현하여 사용하게 될 것입니다.

### `getUpdateTag`와 `handleUpdateTag`
```java
public CompoundNBT getUpdateTag()
public void handleUpdateTag(BlockState state, CompoundNBT nbt)
```
`getUpdateTag`와 `handleUpdateTag`는 청크의 로딩 등의 상황에서 자동으로 전송되는 정보입니다. `getUpdateTag`가 전송될 NBT 데이터를 정의하며, `handleUpdateTag`가 클라이언트 사이드에서 전달받은 데이터의 처리를 정의합니다.

재정의되지 않았을 시 `getUpdateTag`는 `writeInternal`를 호출한 NBT를 반환하며, `handleUpdateTag`는 `this.read()`를 호출합니다.

아래는 무지개 분수의 구현입니다.
```java
@Override public CompoundNBT getUpdateTag(){
    CompoundNBT nbt = super.getUpdateTag();
    nbt.putInt("color", color);
    return nbt;
}
```
`super.getUpdateTag()`의 결과값에 데이터를 추가하세요. 내부 데이터가 없으면 `handleUpdateTag`가 동작하지 않습니다.

```java
@Override public void handleUpdateTag(BlockState state, CompoundNBT nbt){
    super.handleUpdateTag(state, nbt);
    this.color = nbt.getInt("color");
}
```
`handleUpdateTag`는 비교적 단순한 NBT 읽기를 수행합니다.

### `getUpdatePacket`과 `onDataPacket`
```java
@Nullable public SUpdateTileEntityPacket getUpdatePacket()
public void onDataPacket(NetworkManager net, SUpdateTileEntityPacket pkt)
```
`getUpdatePacket`과 `onDataPacket`은 원하는 타이밍을 정하여 보낼 수 있는 정보입니다. `getUpdatePacket`은 전송될 패킷을 생성하며, `onDataPacket`은 전달받은 패킷을 핸들링합니다. `getUpdatePacket`에서 null을 반환할 경우 아무 데이터도 전송되지 않습니다.

재정의하지 않았을 시 위 두 메소드는 아무 일도 하지 않습니다.

패킷을 전송시키기 위해서는 먼저 월드에게 패킷 전송을 요청해야 합니다. 패킷 전송 요청은 다음 메소드 콜을 통해 처리됩니다.
```java
world.notifyBlockUpdate(BlockPos pos, BlockState newState, BlockState oldState, int flags)
```
위 메소드는 서버에서 호출되었을 경우 해당 타일엔티티에서 패킷을 생성하여 전송시키도록 합니다. `state` 값들은 블럭스테이트가 변하지 않았으니 같은 블럭스테이트를 넣어줘도 무방합니다. `flags` 값은 클라이언트에서 사용되며, 이 상황에서는 아무 값이나 넣어도 차이가 없습니다.

위 메소드를 호출하도록 변경한 타일엔티티의 `tick` 코드입니다.
```java
@Override public void tick(){
    if(!world.isRemote&&world.getGameTime()%20==0){
        color = RNG.nextInt(0x1000000);
        world.notifyBlockUpdate(pos, getBlockState(), getBlockState(), 0); // 새 코드
            // color가 바뀐 직후에 world에 이 타일엔티티의 업데이트를 예약시킵니다.
            // 만일 다른 곳에서 color를 바꾸는 행동을 한다면, 그 행동 이후에도 notifyBlockUpdate를 호출해 주어야 합니다.
    }
}
```

패킷은 다음과 같이 생성할 수 있습니다.
```java
@Override public SUpdateTileEntityPacket getUpdatePacket(){
    CompoundNBT nbt = new CompoundNBT();
    nbt.putInt("color", color);
    return new SUpdateTileEntityPacket(pos, 0, nbt);
}
```
`SUpdateTileEntityPacket` 생성자의 첫 번째 인자는 `BlockPos`이며, 세 번째 인자는 NBT 데이터입니다.

두 번째 데이터는 패킷의 타입을 지정합니다. 0의 경우 별 다른 일은 없습니다. 1을 입력할 경우 타일엔티티의 `read` 메소드를 호출해 줍니다. 2부터의 번호는 특정 바닐라 타일엔티티를 위해 정해진 넘버링이며, 모장 직원의 75%가 다형성의 ㄷ조차 모른다는 사실을 드러내는 강력한 증거입니다. *(고마워요 모장!)*

```java
@Override public void onDataPacket(NetworkManager net, SUpdateTileEntityPacket pkt){
    CompoundNBT nbt = pkt.getNbtCompound();
    this.color = nbt.getInt("color");
}
```
전달받은 패킷의 NBT 데이터는 패킷 인스턴스 내부에 존재합니다.

> 패킷의 `read`를 호출하는 옵션을 이용해 `write`를 통해 쓰여진 NBT를 직접 전달하는 방식이 괜찮아 보일 수도 있지만, 이는 좋은 구현이 아닙니다. `read`와 `write`는 저장을 위해 쓰여지는 정보인 반면, 위 데이터는 통신에 사용되기 때문입니다. 패킷에 사용되는 데이터는 가급적이면 경량화시키는 것이 좋으며, `write`에서 전달되는 쓸모 없는 내부 정보와 클라이언트가 알 필요 없는 내용까지 포함시키는 것은 자원의 낭비입니다. 따라서 패킷 타입은 0으로 명시한 다음 `onDataPacket`에서 핸들링 방법을 명시하는 것이 좋습니다. 이는 위 `getUpdateTag`를 직접 구현하는 것이 좋은 이유이기도 합니다. 비록 `handleUpdateTag`가 `read`를 호출하기는 해도, 패킷을 통해 전달되는 정보를 줄이는 것은 좋은 습관입니다.
> 
> 또한 `getUpdateTag`는 일명 "죽은 청크(?)"를 만드는 장본인이기도 합니다. `getUpdateTag`로 반환된 정보는 청크 단위로 묶여서 하나의 거대한 패킷이 됩니다. 만약 이 패킷의 크기가 한계치를 초과하게 되면 해당 청크를 로드하려 하는 모든 플레이어를 뱉어내게 되며, 이는 해당 청크의 주변 지대 전체를 접근 불가능한 상태로 만들게 됩니다. 모드 마인크래프트를 너무 열정적으로 플레이하게 되면 한 번 쯤 겪게 되는 일 중 하나입니다.
> 
> 다행히도 저는 매사에 열정적이지 못한 남자이기 때문에 위와 같은 대재앙을 겪은 적은 없습니다.

이렇게 해서 타일엔티티의 수정본이 완성되었습니다. 한꺼번에 보자면 다음과 같습니다.
```java
public class RainbowFountainTileEntity extends TileEntity implements ITickableTileEntity{
    private static final Random RNG = new Random();

    private int color = 0xFFFFFF;

    public RainbowFountainTileEntity(){
        super(Contents.RAINBOW_FOUNTAIN_TE.get());
    }

    public int getColor(){
        return color;
    }

    @Override public void tick(){
        if(!world.isRemote&&world.getGameTime()%20==0){
            color = RNG.nextInt(0x1000000);
            world.notifyBlockUpdate(pos, getBlockState(), getBlockState(), 0);
        }
    }

    @Override public CompoundNBT getUpdateTag(){
        CompoundNBT nbt = super.getUpdateTag();
        nbt.putInt("color", color);
        return nbt;
    }

    @Override public void handleUpdateTag(BlockState state, CompoundNBT nbt){
        super.handleUpdateTag(state, nbt);
        this.color = nbt.getInt("color");
    }

    @Override public SUpdateTileEntityPacket getUpdatePacket(){
        CompoundNBT nbt = new CompoundNBT();
        nbt.putInt("color", color);
        return new SUpdateTileEntityPacket(pos, 0, nbt);
    }

    @Override public void onDataPacket(NetworkManager net, SUpdateTileEntityPacket pkt){
        CompoundNBT nbt = pkt.getNbtCompound();
        this.color = nbt.getInt("color");
    }
}
```
위 코드는 다음과 같이 작동합니다.

![rainbow fountain (fixed)](https://github.com/Tictim/Syncing-TileEntity/blob/master/docs/rainbow-fountain-fixed.gif?raw=true)

와!!!

# 부록

강좌는 이것으로 끝났습니다. 하지만 강좌 안에 우리가 지나치고 간 부분이 하나 있는데... 바로 **아이템의 동기화**입니다. 우리는 아이템에 색을 입히는 코드를 서버사이드로 옮기기만 하고 색을 동기화하는 일에 대해서는 아무런 작업을 하지 않았지만, 기능 자체는 완벽하게 동작합니다.

아무래도 우리가 놓치고 있는 부분이 있는 것 같군요. 색을 입히는 코드를 다시 한 번 봅시다.
```java
ItemStack stack = player.getHeldItem(hand);
if(!stack.isEmpty()&&stack.getItem() instanceof IDyeableArmorItem){
    IDyeableArmorItem i = (IDyeableArmorItem)stack.getItem();
    i.setColor(stack, rainbowFountain.getColor());
}
```
색을 입히는 내부 코드는 `IDyeableArmorItem` 인터페이스를 통해 처리됩니다. 해당 인터페이스의 `setColor` 메소드는 다음과 같이 구현되어 있습니다.
```java
default void setColor(ItemStack stack, int color) {
    stack.getOrCreateChildTag("display").putInt("color", color);
}
```
아이템의 색은 ItemStack 자체의 내부 NBT 데이터를 통해 저장됩니다. 그리고 **NBT 데이터의 변화는 자동으로 전송**되기 때문에, 우리는 아무런 처리를 해 줄 필요도 없습니다.

하지만 ItemStack 또한 모든 정보가 전달되는 것은 아닙니다. Capability의 경우에는 동기화가 되지 않으며, 여러분이 정보를 전달하는 코드를 직접 작성해 주셔야 합니다. 사용할 수 있는 전송 포맷이 이미 존재했던 타일엔티티와 달리, 이 쪽은 인벤토리 변화를 감지하여 정해진 패킷을 보내는, "제대로 된" 코드를 작성해야 합니다. 이를 위해서는 한 플레이어의 인벤토리를 관리하는 리스너 인스턴스를 플레이어 로그인마다 생성하여 관리하는 형태의 시스템을 짜는 것이 편할 것입니다.

자, 저도 여러분에게 아이템의 Capability를 동기화시키는 법에 대해서 가르쳐드리고 싶습니다만 본 강좌의 목적과는 거리가 멀며, 무엇보다 책의 여백이 부족하여 정확한 방법을 가르쳐드리기는 힘든 점 양해 부탁드립니다. 위 시스템은 인터넷 어딘가에서 이미 다른 여러 사람들이 구현해 놓은 예제가 있으니 알아서 찾아 보시기 바랍니다...포지포럼 어흠! Choonsterㅇ으흠!!