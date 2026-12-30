<template>
  <v-container class="py-10">
    <v-row>
      <v-col cols="12">
        <TextMainTitle title="応募方法" section-id="participationGuide" />
        <div class="mt-3 text-body d-flex flex-column ga-2">
          <p>現在、下記に表示されている内容を募集中です（表示期間外は何も表示されません）。<br>詳細は各項目をご確認ください。</p>
        </div>
      </v-col>
    </v-row>
    <UtilPhase>
      <template v-for="k in ['GM1', 'GM2']" :key="k" v-slot:[k]>
        <v-row>
          <v-col cols="12">
            <TextMainTitle title="DM/GM募集要項" section-id="dmRecruit" />
            <div class="mt-3 text-body d-flex flex-column ga-2">
              <div>
                <p class="text-subtitle-1"><strong>【募集日程】</strong></p>
                <p>2027年1月16日(土)〜2027年2月14日(日) 23:59まで</p>
                <p>応募結果連絡：エントリー終了後にご連絡します<br>※応募多数の場合、抽選とさせていただきます</p>
              </div>
              <div>
                <p class="text-subtitle-1"><strong>【参加費】</strong></p>
                <p>DM/GM参加：500円(学生は500円引き、要学生証提示)</p>
              </div>
              <div>
                <p class="text-subtitle-1"><strong>【応募方法】</strong></p>
                <p>下記ボタンから応募フォームを開き、必要事項を記入してください。</p>
                <div class="my-4">
                  <v-btn
                    size="large"
                    color="accent"
                    rounded="lg"
                    elevation="2"
                    append-icon="mdi-open-in-new"
                    class="font-weight-bold"
                    :href="FORM_URLS.GM"
                    target="_blank"
                  >
                    DM/GM応募フォームを開く
                  </v-btn>
                  <p class="mt-2">※外部のページ(Googleフォーム)が開きます</p>
                </div>
                <p>応募が完了すると、応募時に入力いただいたアドレス宛に自動返信メールが送信されます。応募内容は自動返信メールでご確認いただけます。</p>
                <p>24時間経ってもメールの返信がない場合、送信エラーの可能性があります。<br>不着の場合、お手数ですがXでのDMまたはメール・お問い合わせにてご連絡ください。</p>
              </div>
              <div>
                <p class="text-subtitle-1"><strong>【キャンセルについて】</strong></p>
                <p>キャンセルの場合、下記メールアドレスまたはDiscordにてご連絡ください。<br>卓分けが確定後の場合、必ずDiscordで他PLの方にもご連絡をお願いします。<br>また、可能であれば代わりのマスターの方をご紹介ください。
                </p>
              </div>
              <div>
                <p class="text-subtitle-1"><strong>【連絡先メールアドレス】</strong></p>
                <p>DAC東北運営へのお問い合わせはXでのDMまたはメニューのお問い合わせフォーム、Discordまでお問い合わせください。</p>
                <p>DAC東北へメールでお問い合わせ頂く場合は<span class="font-weight-bold" :style="{ color: primary }">dac.tohoku.d20@gmail.com</span>までお問い合わせください。</p>
              </div>
            </div>
          </v-col>
        </v-row>
      </template>
      <template v-for="k in ['PL1', 'PL2']" :key="k" v-slot:[k]>
        <v-row>
          <v-col cols="12">
            <TextMainTitle title="PL募集要項" section-id="plRecruit" />
            <div class="mt-3 text-body d-flex flex-column ga-2">
              <div>
                <p class="text-subtitle-1"><strong>【募集日程】</strong></p>
                <p>2027年2月23日(火祝)〜2027年3月22日(月祝) 23:59まで</p>
                <p>卓分け結果発表：2027年3月末〜4月頭頃</p>
              </div>
              <div>
                <p class="text-subtitle-1"><strong>【参加費】</strong></p>
                <p>一般：1,500円、学生：1,000円(要学生証提示)</p>
              </div>
              <div>
                <p class="text-subtitle-1"><strong>【応募方法】</strong></p>
                <p>下記ボタンから応募フォームを開き、必要事項を記入してください。</p>
                <div class="my-4">
                  <v-btn
                    size="large"
                    color="accent"
                    rounded="lg"
                    elevation="2"
                    append-icon="mdi-open-in-new"
                    class="font-weight-bold"
                    :href="FORM_URLS.PL"
                    target="_blank"
                  >
                    PL応募フォームを開く
                  </v-btn>
                  <p class="mt-2">※外部のページ(Googleフォーム)が開きます</p>
                </div>
                <p>応募が完了すると、応募時に入力いただいたアドレス宛に自動返信メールが送信されます。応募内容は自動返信メールでご確認いただけます。</p>
                <p>24時間経ってもメールの返信がない場合、送信エラーの可能性があります。<br>不着の場合、お手数ですがメール・お問い合わせにてご連絡ください。</p>
              </div>
              <div>
                <p class="text-subtitle-1"><strong>【キャンセルについて】</strong></p>
                <p>キャンセルの場合、下記メールアドレスにご連絡ください。<br>卓分けが確定後の場合、必ずDiscordでDM・他PLの方にご連絡をお願いします。
                </p>
              </div>
              <div>
                <p class="text-subtitle-1"><strong>【当日について】</strong></p>
                <p>交流推進のため、参加中はネックパスの着用をお願いします。</p>
                <p class="font-weight-bold">協力的な卓への参加ができない方はPL応募を控えるようにお願いいたします。<br />DAC東北において人間関係のトラブルや同類のトラブルが発生した場合、DM/GMまたはスタッフの権限において途中退席および今後の参加をお断りする場合があります。<br />予めご了承ください。</p>
              </div>
              <div>
                <p class="text-subtitle-1"><strong>【連絡先メールアドレス】</strong></p>
                <p>DAC東北運営へのお問い合わせはXでのDMまたはメニューのお問い合わせフォーム、Discordまでお問い合わせください。</p>
                <p>DAC東北へメールでお問い合わせ頂く場合は<span class="font-weight-bold" :style="{ color: primary }">dac.tohoku.d20@gmail.com</span>までお問い合わせください。</p>
              </div>
            </div>
          </v-col>
        </v-row>
      </template>
    </UtilPhase>
    <UtilPhase once>
      <template v-for="k in ['GM1', 'GM2', 'PL1', 'PL2']" :key="k" v-slot:[k]>
        <v-row>
          <v-col cols="12">
            <TextMainTitle title="懇親会について" section-id="party" />
            <div class="mt-3 text-body d-flex flex-column ga-2">
              <p>「DAC東北 2027」の懇親会については、現在開催を検討中です。<br>詳細は別途、参加者向けのDiscordにてご案内いたします。</p>
            </div>
          </v-col>
        </v-row>
      </template>
    </UtilPhase>
  </v-container>
</template>

<script setup lang="ts">
import { FORM_URLS } from '~/config/forms'

useSiteMeta({
  title: '参加方法・エントリー受付',
  description: 'DAC東北 2027への参加方法。DM/GM募集（1月16日〜2月14日）、PL募集（2月23日〜3月22日）。参加費、エントリー方法、懇親会情報を掲載。',
  keywords: 'DAC東北,参加方法,GM募集,DM募集,PL募集,エントリー,応募,懇親会'
})

const primary = 'rgb(var(--v-theme-primary))'
</script>
