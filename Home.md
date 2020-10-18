이 튜토리얼에서는 마인크래프트 내에서의 서버-클라이언트의 간단한 구조와, 이에 맞춰 코드를 짜는 방법에 대해 다룹니다.

기준 버전은 1.16입니다.


# 문제
제대로 된 코드를 알기 위해서는 먼저 잘못된 코드가 무엇인지 또한 알아야 합니다. 이해를 돕기 위해 간단한 블럭을 하나 만들어봅시다: 이름하여 _무지개 분수!_

[concept.png]

_무지개 분수_는 액체가 담긴 바가지 모양의 단일 블럭입니다. 액체의 색은 일정 주기마다 무작위 RGB 색으로 변합니다.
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

[rainbow-fountain.gif]
색이 입혀지기는 하니 완전히 망가져 있는 것은 아니지만, 적어도 완성까지는 시간이 좀 걸릴 것 같군요. 위 예제는 큰 오류를 하나 가지고 있습니다. 조금 시간을 들여 조사한다면 한 개를 더해서요.

첫 번째 오류는 사진에서 보이듯이 **분수의 색과 실제 입혀지는 색이 전혀 일치하지 않는다**는 것입니다. 코드상에서는 분명 타일엔티티의 색을 그대로 가져왔는데, 어떻게 된 일일까요?
퀵슬롯 UI를 자세히 보시면 색이 빠르게 두 번 입혀지는 것을 보실 수 있습니다. print문을 도배해서 디버깅해 보면 이는 분명해지는데, 색이 입혀지는 코드가 두 번 호출되는 것을 보실 수 있습니다. 색을 입히는 코드뿐만이 아닙니다. 타일엔티티 내부 업데이트 또한 두 번 호출됩니다.

두 번째 오류는 사진에서는 보이지 않지만, 나갔다 들어오거나, 아이템을 어딘가로 옮기거나, 바닥으로 던지거나 하는 등 상호작용을 하면 가끔 아이템의 색깔이 바뀝니다.

개인적인 경험으로, 이런 식으로 절대 일어나서는 아니 될 것 같은 오류를 마주하게 된다면, 보통 원인은 기본적인 시스템에 대한 이해 부족에서 발생한 것으로 드러나게 됩니다. 여기서 여러분이 놓치고 있는 기본적인 시스템은... **서버**와 **클라이언트**의 상호관계입니다.

# 서버와 클라이언트


# 3


# 부록