<template>
  <div class="schedule-panel card">
    <h3>📅 今日日程安排</h3>
    <p class="hint">为每位练习生选择活动，同活动一起训练可提升默契</p>

    <div v-if="scheduleEstimate" class="estimate-summary">
      <div class="est-item">
        <span class="est-label">💰 预计支出</span>
        <span class="est-val money">-¥{{ scheduleEstimate.totalMoneyCost.toLocaleString() }}</span>
      </div>
      <div v-if="scheduleEstimate.totalFansGain > 0" class="est-item">
        <span class="est-label">👥 预计粉丝</span>
        <span class="est-val fans">+{{ scheduleEstimate.totalFansGain.toLocaleString() }}</span>
      </div>
      <div class="est-item">
        <span class="est-label">🏠 日常运营</span>
        <span class="est-val">-¥{{ scheduleEstimate.totalDailyCost.toLocaleString() }}</span>
      </div>
    </div>

    <div v-if="scheduleEstimate?.warnings?.length > 0" class="warnings-box">
      <div
        v-for="(w, i) in scheduleEstimate.warnings"
        :key="i"
        class="warn-item"
        :class="w.level"
      >
        ⚠️ {{ w.traineeName }}：{{ w.text }}
      </div>
    </div>

    <div class="schedule-list">
      <div
        v-for="trainee in schedulable"
        :key="trainee.id"
        class="schedule-row"
      >
        <div class="row-header">
          <span class="name">{{ trainee.name }}</span>
          <span class="status-mini">
            疲{{ trainee.fatigue }} 压{{ trainee.stress }}
          </span>
        </div>

        <span v-if="trainee.illnessDays > 0" class="ill-tag">休养中</span>

        <div v-else class="row-content">
          <div class="activity-btns">
            <button
              v-for="(act, key) in activities"
              :key="key"
              class="act-btn"
              :class="{
                active: schedule[trainee.id] === key,
                recommended: isRecommended(trainee.id, key),
                warning: hasWarning(trainee.id, key),
                danger: hasDanger(trainee.id, key),
              }"
              :title="buildTooltip(trainee, key)"
              @click="$emit('set', trainee.id, key)"
            >
              {{ act.icon }}
              <span v-if="isTopRecommendation(trainee.id, key)" class="rec-badge">★</span>
            </button>
          </div>

          <div v-if="schedule[trainee.id]" class="chosen-info">
            <span class="chosen-label">{{ activities[schedule[trainee.id]]?.label }}</span>
            <div v-if="getTraineeEstimate(trainee.id)" class="mini-est">
              <span v-for="(v, k) in getTraineeEstimate(trainee.id).statGains" :key="k" class="gain stat">
                +{{ v }}{{ statLabels[k] }}
              </span>
              <span v-if="getTraineeEstimate(trainee.id).fatigueChange !== 0" class="gain" :class="getTraineeEstimate(trainee.id).fatigueChange > 0 ? 'fatigue' : 'recovery'">
                {{ getTraineeEstimate(trainee.id).fatigueChange > 0 ? '+' : '' }}{{ getTraineeEstimate(trainee.id).fatigueChange }}疲
              </span>
              <span v-if="getTraineeEstimate(trainee.id).stressChange !== 0" class="gain" :class="getTraineeEstimate(trainee.id).stressChange > 0 ? 'stress' : 'recovery'">
                {{ getTraineeEstimate(trainee.id).stressChange > 0 ? '+' : '' }}{{ getTraineeEstimate(trainee.id).stressChange }}压
              </span>
              <span v-if="getTraineeEstimate(trainee.id).fansGain > 0" class="gain fans">
                +{{ getTraineeEstimate(trainee.id).fansGain }}粉
              </span>
            </div>
          </div>

          <div v-else class="rec-hint">
            <span v-if="getTopRec(trainee.id)" class="rec-tag">
              推荐：{{ activities[getTopRec(trainee.id)?.key]?.icon }}
              {{ activities[getTopRec(trainee.id)?.key]?.label }}
              <span class="rec-reason">{{ getTopRec(trainee.id)?.reason }}</span>
            </span>
          </div>
        </div>

        <div v-if="schedule[trainee.id] && getRowWarnings(trainee.id).length > 0" class="row-warns">
          <span
            v-for="(w, i) in getRowWarnings(trainee.id)"
            :key="i"
            class="row-warn"
            :class="w.level"
          >
            ⚠️ {{ w.text }}
          </span>
        </div>
      </div>
    </div>

    <div class="legend">
      <span v-for="(act, key) in activities" :key="key" class="legend-item">
        {{ act.icon }} {{ act.label }} ¥{{ act.moneyCost }}
      </span>
      <span class="legend-item rec">★ 推荐活动</span>
    </div>

    <div class="actions">
      <button class="btn ghost" @click="$emit('clear')">清空</button>
      <button class="btn primary" :disabled="!canEnd" @click="$emit('end-day')">
        结束今日 →
      </button>
    </div>
    <p v-if="!canEnd" class="warn">请为所有可安排的练习生选择日程</p>
  </div>
</template>

<script setup>
import { computed } from 'vue'
import { GAME_CONFIG } from '../config/gameConfig'

const props = defineProps({
  trainees: Array,
  schedule: Object,
  canEnd: Boolean,
  getRecommendations: Function,
  getEstimate: Function,
  getWarnings: Function,
  scheduleEstimate: Object,
})

defineEmits(['set', 'clear', 'end-day'])

const activities = GAME_CONFIG.activities
const statLabels = GAME_CONFIG.statLabels

const schedulable = computed(() =>
  props.trainees.filter((t) => t.status !== 'left')
)

function getRecommendationsFor(traineeId) {
  if (!props.getRecommendations) return []
  return props.getRecommendations(traineeId) || []
}

function getTopRec(traineeId) {
  const recs = getRecommendationsFor(traineeId)
  return recs[0] || null
}

function isRecommended(traineeId, activityKey) {
  const recs = getRecommendationsFor(traineeId)
  return recs.some((r) => r.key === activityKey)
}

function isTopRecommendation(traineeId, activityKey) {
  const top = getTopRec(traineeId)
  return top && top.key === activityKey
}

function getTraineeEstimate(traineeId) {
  if (!props.getEstimate || !props.schedule[traineeId]) return null
  return props.getEstimate(traineeId, props.schedule[traineeId])
}

function getRowWarnings(traineeId) {
  if (!props.getWarnings || !props.schedule[traineeId]) return []
  return props.getWarnings(traineeId, props.schedule[traineeId]) || []
}

function hasWarning(traineeId, activityKey) {
  if (!props.getWarnings) return false
  const warnings = props.getWarnings(traineeId, activityKey) || []
  return warnings.some((w) => w.level === 'warning')
}

function hasDanger(traineeId, activityKey) {
  if (!props.getWarnings) return false
  const warnings = props.getWarnings(traineeId, activityKey) || []
  return warnings.some((w) => w.level === 'danger')
}

function buildTooltip(trainee, activityKey) {
  const act = activities[activityKey]
  const parts = [`${act.label} ¥${act.moneyCost}`]

  if (props.getEstimate) {
    const est = props.getEstimate(trainee.id, activityKey)
    if (est) {
      for (const [k, v] of Object.entries(est.statGains)) {
        parts.push(`+${v} ${statLabels[k]}`)
      }
      if (est.fansGain > 0) parts.push(`+${est.fansGain} 粉丝`)
      parts.push(`${est.fatigueChange > 0 ? '+' : ''}${est.fatigueChange} 疲劳`)
      parts.push(`${est.stressChange > 0 ? '+' : ''}${est.stressChange} 压力`)
    }
  }

  if (props.getWarnings) {
    const warnings = props.getWarnings(trainee.id, activityKey) || []
    for (const w of warnings) {
      parts.push(`⚠️ ${w.text}`)
    }
  }

  const recs = getRecommendationsFor(trainee.id)
  const rec = recs.find((r) => r.key === activityKey)
  if (rec) {
    parts.push(`★ ${rec.reason}`)
  }

  return parts.join(' | ')
}
</script>

<style scoped>
.schedule-panel h3 { margin-bottom: 0.25rem; }

.hint {
  font-size: 0.85rem;
  color: var(--text-muted);
  margin-bottom: 0.75rem;
}

.estimate-summary {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem 1rem;
  background: var(--bg-secondary);
  padding: 0.6rem 0.8rem;
  border-radius: 8px;
  margin-bottom: 0.75rem;
}

.est-item {
  display: flex;
  align-items: center;
  gap: 0.35rem;
  font-size: 0.8rem;
}

.est-label { color: var(--text-muted); }
.est-val { font-weight: 600; }
.est-val.money { color: var(--danger); }
.est-val.fans { color: var(--accent); }

.warnings-box {
  display: flex;
  flex-direction: column;
  gap: 0.3rem;
  margin-bottom: 0.75rem;
}

.warn-item {
  padding: 0.4rem 0.7rem;
  border-radius: 6px;
  font-size: 0.8rem;
  border-left: 3px solid;
}

.warn-item.warning {
  background: var(--warning-soft);
  border-color: var(--warning);
  color: var(--warning-text);
}

.warn-item.danger {
  background: var(--danger-soft);
  border-color: var(--danger);
  color: var(--danger);
}

.schedule-list {
  display: flex;
  flex-direction: column;
  gap: 0.8rem;
  margin-bottom: 1rem;
}

.schedule-row {
  display: flex;
  flex-direction: column;
  gap: 0.4rem;
  padding: 0.7rem;
  background: var(--bg-secondary);
  border-radius: 8px;
}

.row-header {
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.name {
  font-weight: 600;
  font-size: 0.9rem;
}

.status-mini {
  font-size: 0.7rem;
  color: var(--text-muted);
  background: var(--bg-card);
  padding: 0.1rem 0.4rem;
  border-radius: 4px;
}

.row-content {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 0.5rem;
}

.activity-btns {
  display: flex;
  gap: 0.35rem;
}

.act-btn {
  position: relative;
  width: 36px;
  height: 36px;
  border: 1px solid var(--border);
  border-radius: 8px;
  background: var(--bg-card);
  cursor: pointer;
  font-size: 1rem;
  transition: all 0.15s;
}

.act-btn:hover { border-color: var(--accent); }
.act-btn.active {
  background: var(--accent-soft);
  border-color: var(--accent);
  transform: scale(1.08);
}
.act-btn.recommended {
  border-color: var(--accent);
  box-shadow: 0 0 0 2px var(--accent-soft);
}
.act-btn.warning {
  border-color: var(--warning);
}
.act-btn.danger {
  border-color: var(--danger);
  background: var(--danger-soft);
}

.rec-badge {
  position: absolute;
  top: -4px;
  right: -4px;
  font-size: 0.7rem;
  color: var(--accent);
  background: var(--bg-card);
  border-radius: 50%;
  width: 14px;
  height: 14px;
  display: flex;
  align-items: center;
  justify-content: center;
  border: 1px solid var(--accent);
}

.chosen-info {
  display: flex;
  align-items: center;
  gap: 0.4rem;
  flex-wrap: wrap;
}

.chosen-label {
  font-size: 0.8rem;
  color: var(--accent);
  font-weight: 600;
}

.mini-est {
  display: flex;
  flex-wrap: wrap;
  gap: 0.25rem;
}

.gain {
  font-size: 0.7rem;
  padding: 0.1rem 0.35rem;
  border-radius: 4px;
  background: var(--bg-card);
}

.gain.stat { color: var(--accent); }
.gain.fatigue { color: var(--warning); }
.gain.stress { color: var(--danger); }
.gain.fans { color: var(--accent); }
.gain.recovery { color: var(--success, #22c55e); }

.rec-hint {
  font-size: 0.75rem;
  color: var(--text-muted);
}

.rec-tag {
  background: var(--accent-soft);
  color: var(--accent);
  padding: 0.2rem 0.5rem;
  border-radius: 6px;
  font-weight: 500;
}

.rec-reason {
  margin-left: 0.4rem;
  color: var(--text-muted);
  font-weight: 400;
}

.row-warns {
  display: flex;
  flex-direction: column;
  gap: 0.2rem;
}

.row-warn {
  font-size: 0.75rem;
  padding: 0.25rem 0.5rem;
  border-radius: 4px;
}

.row-warn.warning {
  background: var(--warning-soft);
  color: var(--warning-text);
}

.row-warn.danger {
  background: var(--danger-soft);
  color: var(--danger);
}

.ill-tag {
  font-size: 0.8rem;
  color: var(--warning);
}

.legend {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem 1rem;
  font-size: 0.75rem;
  color: var(--text-muted);
  margin-bottom: 1rem;
}

.legend-item.rec {
  color: var(--accent);
}

.actions {
  display: flex;
  gap: 0.75rem;
  justify-content: flex-end;
}

.warn {
  text-align: right;
  font-size: 0.8rem;
  color: var(--warning);
  margin-top: 0.5rem;
}
</style>
