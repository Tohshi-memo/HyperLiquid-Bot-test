# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-02T10:37:27.477478+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.054` n `13`; crypto_alt avg `0.1058` n `240`; crypto_major avg `-0.0283` n `8`; equity avg `0.1397` n `168`; fx avg `0.0034` n `6`; index avg `0.0097` n `27`; metal avg `0.0621` n `21`; unknown avg `197.719` n `1265`
- 1h: commodity avg `0.0317` n `13`; crypto_alt avg `-0.1762` n `240`; crypto_major avg `-0.3713` n `8`; equity avg `-0.1766` n `168`; fx avg `0.016` n `6`; index avg `-0.007` n `27`; metal avg `0.0441` n `21`; unknown avg `5.3058` n `1261`
- 4h: commodity avg `0.1245` n `13`; crypto_alt avg `0.178` n `240`; crypto_major avg `-0.4256` n `8`; equity avg `-0.3144` n `168`; fx avg `0.0736` n `6`; index avg `-0.0045` n `27`; metal avg `0.0974` n `21`; unknown avg `7.8024` n `1227`
- 24h: commodity avg `1.1888` n `13`; crypto_alt avg `-1.1534` n `240`; crypto_major avg `-1.8656` n `8`; equity avg `-0.7326` n `168`; fx avg `0.0095` n `6`; index avg `-0.0304` n `27`; metal avg `-0.1206` n `21`; unknown avg `5.4922` n `1106`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.1042`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0754`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0716`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0662`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0645`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0644`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0635`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0603`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0543`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0501`, n `668`, weak_sample_signal
