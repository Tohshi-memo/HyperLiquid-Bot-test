# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-29T05:22:29.091732+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- news_risk_spike: score `75.92` - News risk is high; compare crypto drawdown vs metal/index behavior.

## Class Returns

- 15m: commodity avg `-0.0024` n `13`; crypto_alt avg `0.0726` n `239`; crypto_major avg `0.1538` n `8`; equity avg `0.0017` n `168`; fx avg `0.0013` n `6`; index avg `0.0024` n `27`; metal avg `-0.0` n `20`; unknown avg `0.6399` n `1264`
- 1h: commodity avg `-0.0014` n `13`; crypto_alt avg `0.2322` n `239`; crypto_major avg `0.1621` n `8`; equity avg `0.0332` n `168`; fx avg `0.0006` n `6`; index avg `0.0084` n `27`; metal avg `0.0095` n `20`; unknown avg `0.6358` n `1254`
- 4h: commodity avg `-0.0177` n `13`; crypto_alt avg `0.1638` n `239`; crypto_major avg `0.2064` n `8`; equity avg `0.4133` n `168`; fx avg `0.0039` n `6`; index avg `0.0506` n `27`; metal avg `0.0401` n `20`; unknown avg `0.8559` n `1242`
- 24h: commodity avg `0.0852` n `13`; crypto_alt avg `-2.134` n `239`; crypto_major avg `-0.7969` n `8`; equity avg `0.4205` n `168`; fx avg `-0.0062` n `6`; index avg `0.0404` n `27`; metal avg `0.0588` n `20`; unknown avg `0.6899` n `1055`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1684`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1509`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1384`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1341`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1019`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0999`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0766`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0714`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.068`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.059`, n `668`, weak_sample_signal
