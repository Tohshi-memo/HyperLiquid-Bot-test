# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-15T07:22:22.849755+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_equity_divergence: score `-1.9864` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 4h_crypto_metal_divergence: score `-1.884` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `1.7666` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0051` n `13`; crypto_alt avg `0.2336` n `240`; crypto_major avg `0.0274` n `8`; equity avg `0.1565` n `169`; fx avg `0.0017` n `6`; index avg `0.0149` n `27`; metal avg `0.0512` n `21`; unknown avg `-0.3007` n `1280`
- 1h: commodity avg `-0.0615` n `13`; crypto_alt avg `0.0666` n `240`; crypto_major avg `-0.4539` n `8`; equity avg `0.0941` n `169`; fx avg `-0.0455` n `6`; index avg `0.0303` n `27`; metal avg `0.1308` n `21`; unknown avg `0.0646` n `1258`
- 4h: commodity avg `0.1574` n `13`; crypto_alt avg `-0.7354` n `240`; crypto_major avg `-1.7215` n `8`; equity avg `0.2649` n `169`; fx avg `0.0347` n `6`; index avg `0.0451` n `27`; metal avg `0.1625` n `21`; unknown avg `0.1989` n `1207`
- 24h: commodity avg `-0.2633` n `13`; crypto_alt avg `-4.8428` n `240`; crypto_major avg `-5.3476` n `8`; equity avg `-1.4883` n `169`; fx avg `0.0722` n `6`; index avg `-0.1822` n `27`; metal avg `-0.1608` n `21`; unknown avg `260.7638` n `965`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1561`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1376`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1262`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1178`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1154`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1122`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.108`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1075`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1073`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0997`, n `668`, weak_sample_signal
