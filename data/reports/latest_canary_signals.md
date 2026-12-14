# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-14T23:07:39.753635+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-2.6347` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `2.6237` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_commodity_crypto_divergence: score `-2.5253` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 1h_commodity_crypto_divergence: score `-2.058` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 1h_index_leads_crypto: score `1.9585` - Index perps are stronger than crypto majors; possible risk-on canary.
- 1h_crypto_metal_divergence: score `-1.9089` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_crypto_equity_divergence: score `-1.6941` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 4h_crypto_equity_divergence: score `-1.6813` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.1352` n `13`; crypto_alt avg `0.0114` n `240`; crypto_major avg `0.1078` n `8`; equity avg `0.1815` n `169`; fx avg `-0.0006` n `6`; index avg `0.0269` n `27`; metal avg `0.002` n `21`; unknown avg `3.0354` n `1257`
- 1h: commodity avg `0.1045` n `13`; crypto_alt avg `-1.2308` n `240`; crypto_major avg `-1.9535` n `8`; equity avg `-0.2594` n `169`; fx avg `-0.0017` n `6`; index avg `0.005` n `27`; metal avg `-0.0446` n `21`; unknown avg `280.87` n `1259`
- 4h: commodity avg `-0.1595` n `13`; crypto_alt avg `-2.3772` n `240`; crypto_major avg `-2.6848` n `8`; equity avg `-1.0035` n `169`; fx avg `-0.0063` n `6`; index avg `-0.0611` n `27`; metal avg `-0.0501` n `21`; unknown avg `0.4354` n `1199`
- 24h: commodity avg `-0.0254` n `13`; crypto_alt avg `-3.4711` n `240`; crypto_major avg `-4.1164` n `8`; equity avg `-2.0607` n `169`; fx avg `-0.1562` n `6`; index avg `-0.159` n `27`; metal avg `-0.9121` n `21`; unknown avg `0.944` n `983`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1731`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1439`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1255`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1195`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1161`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1156`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1152`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1019`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0977`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0975`, n `668`, weak_sample_signal
