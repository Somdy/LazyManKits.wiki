一些可能有助于提高 Mod 开发效率的工具类行动. 大多数简明易懂，不过多介绍。

***

### SimpleGridCardSelectBuilder
网格选牌构建器，以下简称 GridBuilder，能快速构造一些简单的选牌行动，避免重复而不必要的行动。

一个简单的例子，从抽牌堆所有技能牌中选择一张升级并移至抽牌堆顶端：

```java
    @Override
    public void use(AbstractPlayer p, AbstractMonster m) {
        addToBot(new SimpleGridCardSelectBuilder(c -> c.type == CardType.SKILL && c.canUpgrade())
                .setForUpgrade(true)
                .setAmount(1)
                .setAnyNumber(false)
                .setCanCancel(false)
                .setShouldMatchAll(true)
                .setMsg("选择升级 1 张牌并将其移至牌堆顶端")
                .setDisplayInOrder(false)
                .setCardGroup(p.drawPile)
                .setManipulator(new GridCardManipulator() {
                    @Override
                    public boolean manipulate(AbstractCard card, int index, CardGroup cardGroup) {
                        card.upgrade();
                        AbstractDungeon.effectsQueue.add(new UpgradeShineEffect(Settings.WIDTH / 2F,
                                Settings.HEIGHT / 2F));
                        AbstractDungeon.effectsQueue.add(new ShowCardBrieflyEffect(card.makeStatEquivalentCopy()));
                        if (p.drawPile.contains(card)) {
                            p.drawPile.removeCard(card);
                            p.drawPile.addToTop(card);
                        }
                        return false;
                    }
                })
        );
    }
```

根据上面的例子，从上往下依次介绍使用的方法，注意，所有的方法返回值都为你所构建的 GridBuilder 本身。

`SimpleGridCardSelectBuilder(Predicate<AbstractCard>...)`: 最常用的构造体，接收可变长度的 `Predicate<AbstractCard>` 参数，也就是说如果你想筛选出符合条件 A 或条件 B 的牌，可以写 `(c -> A, c -> B)`，不过我还是建议你直接写成 `(c -> A || B)`. 一般情况下都只填一个参数。留空即任意牌都符合条件。

`setForUpgrade(boolean)`: 判断该行动是否用于升级卡牌，默认为假。如果不设置为真，那么实际效果将不包含升级预览，同时也不能触发分支升级。一般在选牌数量为 1 时使用，可选牌数大于 1 同样不会有升级预览。类似的方法还有 `setForTransform(boolean)` 和 `setForPurge(boolean)`.

`setAmount(int)`: 选牌数量，即你允许玩家选几张牌。这个数值会根据实际情况变动。比如你允许玩家选择 3 张技能牌，但实际牌堆里只有 1 张技能牌，那么选牌数量就会变成 1.

`setAnyNumber(boolean)`: 决定玩家能否自由选择。例如在可选牌数为 3 的情况下，设为真时，玩家必须选择 3 张牌，为假时，玩家可以只选 1 张牌。默认为假。

`setCanCancel(boolean)`: 决定玩家能否取消（或者说跳过）这次的选牌行为，默认为假，即不可跳过。

`setShouldMatchAll(boolean)`: 在筛选卡牌时判断卡牌是否需要符合所有条件，默认为假。

`setMsg(String)`: 提示文本，默认为空。

`setDisplayInOrder(boolean)`: 是否按顺序显示卡牌，默认为假，即不按顺序显示卡牌。这个一般用于防止玩家判断牌堆顺序。

`setCardGroup(CardGroup...)`: 选牌行动所涉及的牌堆，可变长度参数。如上例中只涉及抽牌堆，所以只传递了 `p.drawPile`. 如果选牌行动要包括抽牌牌和弃牌堆，那么可以写 `.setCardGroup(p.drawPile, p.discardPile)`. 当然你可以根据你的需求创建一个新的牌堆然后传递给 GridBuilder.

`setManipulator(GridCardManipulator)`: 你要对玩家所选择的牌做什么。这是 GridBuilder 的核心之一，你需要传递一个新的 `GridCardManipulator` 类的实例给该方法，该类只有一个方法，`manipulate(AbstractCard card, int index, CardGroup group): boolean` 下面对该方法的参数简要说明。

* `card` 是玩家所选择的牌，在上面的例子中就是玩家想要升级的那张技能牌。
* `index` 是该牌在所有玩家选择的牌中的序号，从 0 开始。例如玩家选择了 3 张牌，先选择了 `打击` ，然后选择了 `防御` ，最后选择的是 `发现` ，那么 `打击` 的序号就是 `0` 而 `发现` 的序号则是 `2`. 这个参数一般用处不大，因为很少情况下才会根据选牌顺序进行操作。
* `group` 没什么用，因为 GridBuilder 内部会新建一个 CardGroup 而不是直接使用你传递的 CardGroup.
* 该方法返回布尔值，但目前没什么用处。

正如前面提到，GridBuilder 只能构建一些简单的选牌行动，过于复杂的选牌行动需要其他 Actions 的配合或是额外写一个专门的 Action. 不过目前我写了那么多奇怪的效果，基本用一个 GridBuilder 就能实现。

***

### SimpleHandCardSelectBuilder
手牌选牌构建器，以下简称 HandBuilder，和 GridBuilder 的目的一样，快速构造一些简单的选牌行动，避免重复而不必要的行动。

一个简单的例子，选择丢弃手牌中最多 3 张牌，每张抽 1 张相同类型的牌：

```java
    @Override
    public void use(AbstractPlayer p, AbstractMonster m) {
        addToBot(new SimpleHandCardSelectBuilder(c -> true)
                .setAmount(magicNumber)
                .setCanPickZero(true)
                .setAnyNumber(true)
                .setMsg("丢弃，每张抽 1 张类型相同的牌")
                .setManipulator(new HandCardManipulator() {
                    @Override
                    public boolean manipulate(AbstractCard card, int index) {
                        p.hand.moveToDiscardPile(card);
                        card.triggerOnManualDiscard();
                        GameActionManager.incrementDiscard(false);
                        addToBot(new DrawExptCardAction(p, 1, c -> c.type == card.type && c != card));
                        return false;
                    }
                })
        );
    }
```

构建一个 HandBuilder 用到的方法和构建一个 GridBuilder 用到的方法大同小异，同样地，返回值也是你所构建的 HandBuilder 本身。下面对一些比较特殊的方法进行说明。

`setCanPickZero(boolean)`: 和 GridBuilder 中的 `setCanCancel` 方法基本一致，决定玩家能否取消这次选牌行为，默认为假。

`setMsg(String)`: 同样是设置提示文本，但要注意手牌选择界面自带 **选择 [可选牌数量] 张牌** 提示文本作为开头。

`setManipulator(HandCardManipulator)`: 你想要对玩家选择的牌进行什么处理，需要传递一个 `HandCardManipulator` 类的实例，该类和前面提到的 `GridCardManipulator` 类似，只有一个方法 `manipulate(AbstractCard card, int index): boolean`.

* `card` 是玩家所选择的牌，在上面的例子中就是玩家想要丢弃的牌。
* `index` 是该牌在所有玩家选择的牌中的序号，从 0 开始。一般在屏幕上最左边的牌序号就是 0.
* 该方法返回布尔值，和 `GridCardManipulator` 不同，该方法返回的布尔值决定了玩家所选牌的最终去向。返回真时，玩家所选的牌会回到玩家手牌，返回假时，选择的牌不会回到手牌，但此时如果你不决定 `card` 的最终去向，那么它会不存在任何地方，简称——出 bug.

***

### SimpleXCostActionBuilder
X 费行动构建器，以下简称 XCostBuilder. XCostBuilder 可以用于构建一些简单的 X 费行动，原版的所有 X 费都可以用 XCostBuilder 构建。墨水瓶等原版有关 X 费的效果都会在 XCostBuilder 内部进行处理，你在构建行动时无需考虑这些东西。不过 XCostBuilder 目前写得有点抽象，所以这里只是举几个例子。

首先举个用 XCostBuilder 构建原版 [聚能成刃](https://slay-the-spire.fandom.com/wiki/Conjure_Blade) 行动的例子：

```java
    @Override
    public void use(AbstractPlayer p, AbstractMonster m) {
        addToBot(new SimpleXCostActionBuilder(freeToPlayOnce, energyOnUse, upgraded)
                .addEffect((index, origin) -> origin)
                .addUpgradeModifier((index, origin) -> origin + 1)
                .addAction(effect -> {
                    Expunger card = new Expunger();
                    card.setX(effect);
                    addToTop(new MakeTempCardInDrawPileAction(card, 1, true, true));
                })
                .build()
        );
    }
```

还有一个例子来源于原始进化 Mod 中猎人某张卡的[某个分支](https://github.com/Somdy/PrimitiveEvolution/blob/ca434c9a441e4649819dbd76dcafe4f97aaac23c/src/main/java/rs/primitiveevolution/cards/silent/SkewerEvo.java#L129)，其效果为 _造成 N 点伤害 X 次。每次造成未被格挡的伤害时，获得等量的格挡。_ ：

```java
    @Override
    public void use(AbstractPlayer p, AbstractMonster m) {
        addToBot(new SimpleXCostActionBuilder(freeToPlayOnce, energyOnUse, upgraded)
                .addEffect((index, origin) -> origin)
                .addAction(effect -> {
                    for (int i = 0; i < effect; i++) {
                        addToBot(new DamageCallbackBuilder(m, crtDmgInfo(p, damage, damageTypeForTurn), BLUNT_LIGHT,
                                c -> {
                                    if (c.lastDamageTaken > 0)
                                        addToTop(new GainBlockAction(p, c, c.lastDamageTaken));
                                }));
                    }
                })
                .build()
        );
    }
```

