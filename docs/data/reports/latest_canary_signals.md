# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-27T12:22:34.561458+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- risk_on_context: score `70.0` - Risk-on score is high; shorts need stricter confirmation.

## Class Returns

- 15m: commodity avg `-0.0128` n `13`; crypto_alt avg `-0.1497` n `240`; crypto_major avg `-0.2767` n `8`; equity avg `0.0051` n `206`; fx avg `0.0121` n `6`; index avg `-0.0003` n `27`; metal avg `0.0014` n `21`; unknown avg `-0.0036` n `1373`
- 1h: commodity avg `0.0038` n `13`; crypto_alt avg `-0.0266` n `240`; crypto_major avg `-0.0608` n `8`; equity avg `0.1326` n `206`; fx avg `0.0149` n `6`; index avg `0.0033` n `27`; metal avg `0.0071` n `21`; unknown avg `0.5947` n `1329`
- 4h: commodity avg `-0.0066` n `13`; crypto_alt avg `0.1292` n `240`; crypto_major avg `-0.0665` n `8`; equity avg `0.0036` n `206`; fx avg `0.0206` n `6`; index avg `0.0096` n `27`; metal avg `0.0051` n `21`; unknown avg `3.5453` n `1329`
- 24h: commodity avg `-0.0509` n `13`; crypto_alt avg `0.1492` n `240`; crypto_major avg `0.3455` n `8`; equity avg `0.4674` n `203`; fx avg `0.0021` n `6`; index avg `0.0145` n `27`; metal avg `0.0572` n `21`; unknown avg `1.6649` n `1049`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1175`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0952`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0911`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0887`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0883`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0848`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0848`, n `668`, weak_sample_signal
- market_context_score -> index_forward_1h_return_pct: corr `0.0803`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0796`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.0788`, n `668`, weak_sample_signal
