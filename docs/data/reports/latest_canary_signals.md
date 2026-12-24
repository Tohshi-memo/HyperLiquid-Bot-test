# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-24T03:07:33.314811+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0034` n `13`; crypto_alt avg `-0.099` n `240`; crypto_major avg `-0.1706` n `8`; equity avg `-0.1136` n `196`; fx avg `0.0082` n `6`; index avg `-0.0165` n `27`; metal avg `0.0107` n `21`; unknown avg `3.1464` n `1351`
- 1h: commodity avg `-0.0368` n `13`; crypto_alt avg `-0.0858` n `240`; crypto_major avg `-0.1239` n `8`; equity avg `0.2613` n `196`; fx avg `-0.0102` n `6`; index avg `0.0225` n `27`; metal avg `0.1321` n `21`; unknown avg `2.0891` n `1350`
- 4h: commodity avg `-0.1651` n `13`; crypto_alt avg `0.1496` n `240`; crypto_major avg `0.3207` n `8`; equity avg `-0.2387` n `196`; fx avg `0.013` n `6`; index avg `-0.066` n `27`; metal avg `0.1422` n `21`; unknown avg `1.9903` n `1336`
- 24h: commodity avg `-0.7852` n `13`; crypto_alt avg `1.1137` n `240`; crypto_major avg `0.5577` n `8`; equity avg `2.0201` n `196`; fx avg `-0.0501` n `6`; index avg `0.1864` n `27`; metal avg `0.484` n `21`; unknown avg `5.7522` n `1104`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1315`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1098`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1068`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0985`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0964`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0888`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.087`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0861`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0818`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `0.0725`, n `668`, weak_sample_signal
